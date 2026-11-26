# Implantação e CI/CD

Item obrigatório do núcleo comum: *CI/CD* e *aplicação em nuvem, pública e estável*. Referência: RFC seção 5.6. O passo a passo da VPS está em `deploy/LEIA-ME.md`; esta página explica o desenho e diz o que já rodou e o que não.

## Estado em 26/11/2026

| Parte | Situação |
|---|---|
| CI (testes e análise) | **funciona**: 5 jobs verdes na `main` em todas as publicações (execuções #31, #36 e #40) e nos PRs #3 a #8 |
| CD (job `publicar`) | **funciona**: primeira execução em 26/11/2026, execução #31, 5 min; resumo do job: "Publicado: commit d9aaeda… em https://medsignal.tech" |
| Job `imagem` | **funciona**: primeira execução na mesma execução #31 |
| Aplicação no ar | `https://medsignal.tech`, publicada **pelo pipeline**, commit `e88be7b` (merge do PR #8, terceira publicação, execução #40: `publicar` em 35 s). Antes da primeira publicação automática a VPS tinha sido publicada à mão, em 24/11 |

**Conferido de fora depois da publicação (26/11/2026):** painel novo no ar (sem a tela App Paciente), `/api/modo-de-teste` passou de 404 para 200, visão rodando com o vídeo de demonstração, `/visao/health` 404, Dozzle pedindo login, rota protegida devolvendo 401 sem token. Os avisos da execução são só de versão do Node nas ações do GitHub. Depois da terceira publicação (26/11/2026, execução #40), conferido de fora: o código do painel publicado não tem mais a faixa de modo de teste, e `/api/modo-de-teste` continua devolvendo `true`.

## O caminho de uma mudança até o ar

mudança no código → PR com os 5 jobs de teste → merge na `qa` → PR `qa` → `main` → merge na `main` → `imagem` e `publicar` (confere o servidor, envia a árvore testada, `atualizar.sh` com volta automática) → teste de fumaça pela internet → `~/medsignal/VERSAO` igual ao commit. Na primeira vez: PR #3 → `qa` (`72b4cac`), PR #4 → `main` (`d9aaeda`), execução #31. Na segunda, com dois ajustes vistos depois da primeira (tema escuro e cache do painel): PR #5 → `qa` (`0ec70b1`), PR #6 → `main` (`9731d8a`), execução #36. Na terceira, para tirar a faixa de modo de teste do site publicado: PR #7 → `qa` (`4807ded`), PR #8 → `main` (`e88be7b`), execução #40, cerca de 3 min do push na `main` até o site atualizado.

**Branches:** a opção do GitHub que apaga a branch de origem depois do merge estava ligada e apagou a `qa` no primeiro merge na `main`. Ela foi desligada em 26/11/2026 e a `qa` recriada a partir da `main`, para o fluxo branch → `qa` → `main` continuar.

## O pipeline (`.github/workflows/ci.yml`)

Gatilhos: `push` e `pull_request` nas branches `main`, `dev` e `qa`. Um push novo cancela a execução anterior da mesma branch, exceto na `main`, onde cancelar no meio deixaria a VPS pela metade.

```
push ──▶ qualidade ─┐
        visao ──────┤
        backend ────┼──▶ (só push na main, só com os 5 verdes) ──▶ imagem
        financeiro ─┤                                         └──▶ publicar ──▶ site conferido
        seguranca ──┘
```

| Job | O que faz |
|---|---|
| `qualidade` | tipos (`tsc`), testes do frontend com cobertura (relatório como artefato) e build de produção |
| `visao` | testes do serviço de visão (`unittest`) e compilação do backend e da visão |
| `backend` | testes de `backend/testes`, sem banco |
| `financeiro` | testes do módulo com Postgres de serviço; constrói a imagem do módulo e confere que o servidor importa dentro dela |
| `seguranca` | Semgrep (falha em ERROR), Bandit (falha em severidade alta), `pip-audit` e `npm audit --audit-level=high` |
| `imagem` | build das imagens Docker de frontend e backend |
| `publicar` | publica na VPS (abaixo), com limite de 45 min |

## Como o `publicar` funciona

1. Confere a **impressão digital do servidor** (`VPS_FINGERPRINT`) antes de mandar qualquer coisa: sem isso, um servidor impostor receberia o código.
2. Envia por `tar` sobre SSH a árvore **exata do commit testado**, sem `--delete`: o que só existe na VPS (`deploy/.env`, vídeo de demonstração, pesos do YOLO, usuários do Dozzle) fica.
3. Roda `deploy/atualizar.sh <sha>`: guarda as imagens atuais como `:anterior`, reconstrói backend, frontend e visão, espera ficarem saudáveis e, **se não ficarem, volta às imagens anteriores** e falha o job. O Caddy só é recriado se o `Caddyfile` mudou, e a configuração nova é validada antes. No fim, importa os registros de ensaio se houver manifesto na VPS (ver [[Decisões técnicas|Decisoes-tecnicas]], item 21); se essa importação falhar, avisa e **não** reverte a publicação.
4. Teste de fumaça pela internet: `/api/tenants`, a página, uma rota protegida devolvendo 401 sem token, e `~/medsignal/VERSAO` igual ao commit.

Configuração no GitHub (feita em 24/11): segredo `VPS_SSH_KEY` e variáveis `VPS_HOST`, `VPS_USER`, `VPS_FINGERPRINT` e `DOMINIO`. O segredo foi usado com sucesso pelo GitHub na primeira publicação, em 26/11/2026.

**Banco não migra sozinho.** O `db/init` só roda na criação do volume, e reaplicar `02_perfis.sql` sobrescreveria permissões editadas pela tela. Mudança de banco é script rodado à mão, de propósito.

**Antes da primeira publicação** foram guardados, na VPS, as imagens do que estava no ar (marca `:antes-do-cd`) e o vídeo de demonstração. O banco de produção não tinha dado a preservar e não é tocado pela publicação.

**Voltar versão.** Automático se a nova não ficar saudável. Depois disso: `git revert` na `main` (o pipeline publica a reversão) ou reexecutar uma execução anterior que deu certo. Limite: se a falha for dentro do `atualizar.sh`, as **imagens** voltam, mas os **arquivos** enviados (compose, código) ficam.

## Produção (`deploy/`)

| Contêiner | Papel |
|---|---|
| `caddy` | único que publica porta (80 e 443), HTTPS automático. `/api/*` (inclusive o WebSocket) vai para a API; `/visao/stream` e `/visao/estado` para a visão; `/logs` para o Dozzle; o resto para o painel |
| `frontend` | build do Vite servido por nginx: `index.html` com `Cache-Control: no-cache` (revalida a cada visita; sem mudança, 304) e `/assets/` com cache de um ano, porque o nome muda a cada build. Assim, depois de uma publicação, o navegador não fica preso na versão antiga |
| `backend` | API |
| `visao` | serviço de visão em contêiner; sem câmera na VPS, lê em laço um arquivo gravado (`demo.mp4`: clipes de atividades normais do UR Fall, sem queda; ver [[Validação do modelo|Validacao-do-modelo]]) |
| `dozzle` | logs dos contêineres, **com login** (conferido em 26/11/2026) |
| `db` | PostgreSQL 16, só na rede interna |

Banco, API e Adminer não publicam porta. `/visao/health` e o resto de `/visao/*` devolvem 404 de propósito: o diagnóstico da visão não fica aberto na internet.

## O que é decisão e o que é limite

- **Deploy por SSH dentro do pipeline.** O Playbook marca deploy por SSH/FTP como "Não Usar" e exige CI/CD. Aqui quem publica é o pipeline, e só a árvore testada; o SSH é o transporte. É uma interpretação do texto, a defender, não uma certeza.
- **Sem *environment* com aprovação.** Seria o controle ideal (um clique antes de publicar), mas não foi configurado; quem controla a publicação é a branch `main`.
- **Tela Saúde na VPS:** o build de produção não recebe `VITE_VISAO_URL`, então o painel procura a visão em `localhost:8001`; e a tela usa `/health`, que o Caddy esconde. Corrigir exige as duas coisas. Ver [[Observabilidade]].
- **`/visao/stream` e `/visao/estado` são públicos**, sem login. O vídeo é a gravação de demonstração, não câmera de paciente.
- Pendência na VPS: configurar a retenção dos clipes no `.env` de lá.
