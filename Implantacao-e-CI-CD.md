# Implantação e CI/CD

Item obrigatório do núcleo comum: *CI/CD* e *aplicação em nuvem, pública e estável*. Referência: RFC seção 5.6. O passo a passo da VPS está em `deploy/LEIA-ME.md`; esta página explica o desenho e diz o que já rodou e o que não.

## Estado em 26/11/2026

| Parte | Situação |
|---|---|
| CI (testes e análise) | **funciona**: 5 jobs verdes na branch de trabalho, última execução #28 (commit `a44400c`) |
| CI na `main` | **vermelho**: os pushes na `main` desde 27/08 falharam; o `ci.yml` da `main` é anterior à correção, que está no PR #3 |
| CD (job `publicar`) | **escrito, nunca executado**. Só roda em push na `main` |
| Job `imagem` | **nunca executado**, pelo mesmo motivo |
| Aplicação no ar | `https://medsignal.tech`, publicada **à mão** em 24/11/2026; não tem os commits de 25/11 e 26/11 |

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

Configuração no GitHub (feita em 24/11): segredo `VPS_SSH_KEY` e variáveis `VPS_HOST`, `VPS_USER`, `VPS_FINGERPRINT` e `DOMINIO`. Um teste de SSH feito a partir do computador passou; **o GitHub nunca usou o segredo**, porque o job nunca rodou.

**Banco não migra sozinho.** O `db/init` só roda na criação do volume, e reaplicar `02_perfis.sql` sobrescreveria permissões editadas pela tela. Mudança de banco é script rodado à mão, de propósito.

**Voltar versão.** Automático se a nova não ficar saudável. Depois disso: `git revert` na `main` (o pipeline publica a reversão) ou reexecutar uma execução anterior que deu certo. Limite: se a falha for dentro do `atualizar.sh`, as **imagens** voltam, mas os **arquivos** enviados (compose, código) ficam.

## Produção (`deploy/`)

| Contêiner | Papel |
|---|---|
| `caddy` | único que publica porta (80 e 443), HTTPS automático. `/api/*` (inclusive o WebSocket) vai para a API; `/visao/stream` e `/visao/estado` para a visão; `/logs` para o Dozzle; o resto para o painel |
| `frontend` | build do Vite servido por nginx |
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
