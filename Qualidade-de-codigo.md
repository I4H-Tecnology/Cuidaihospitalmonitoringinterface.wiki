# Qualidade de código (SonarQube)

Item obrigatório do núcleo comum: *análise estática*. Estado em 26/11/2026: a última análise do Sonar é a de 24/11/2026, no commit `abe8cc5`, com gate aprovado e sem achado aberto. Os commits posteriores passaram no CI, mas não foram analisados no Sonar. No CI ela já existe como Semgrep, Bandit, `pip-audit` e `npm audit` (job `seguranca`, ver [[Decisões técnicas|Decisoes-tecnicas]]). O SonarQube é a análise **complementar, local**: roda no contêiner do compose, não no GitHub Actions (o servidor fica na máquina de quem desenvolve e os runners do GitHub não o alcançam).

## Como reproduzir

Pré-requisitos: Docker; `npm ci` em `frontend/` (o scanner lê `node_modules` para resolver tipos); `SONAR_TOKEN` no `.env` (token do tipo *Global Analysis*, gerado em Administration → Security → Users → Tokens; nunca vai para o Git).

```powershell
docker compose up -d sonarqube              # primeira vez: ~2 min e ~2 GB de RAM; painel em http://localhost:9000
cd frontend; npx vitest run --coverage --coverage.thresholds.autoUpdate=false; cd ..
node scripts/sonar-cobertura.mjs            # ajusta os caminhos do lcov para a raiz do repositório
docker compose run --rm sonar-scanner       # ~2,5 min; sai com código 3 se o Quality Gate falhar
```

Não rode `docker top` nem `ps` durante a análise: o scanner passa o token na linha de comando do processo.

## O que a análise cobre

| Item | Valor |
|---|---|
| Fontes | `backend/app`, `backend/financeiro`, `visao/app` e os scripts de `visao/`, `frontend/src` |
| Testes (fora das fontes) | `backend/testes`, `backend/financeiro/testes`, `visao/testes`, `*.test.ts(x)` |
| Excluído | `node_modules`, `dist`, `coverage`, `__pycache__`, `frontend/src/app/components/ui` e `figma` |
| TypeScript | `frontend/tsconfig.json` em `sonar.typescript.tsconfigPaths`; `node_modules` montado em `/node_modules` para resolver os tipos das bibliotecas |
| Cobertura | só do frontend (Vitest, via lcov). Python é `unittest` e não roda `coverage.py`: o Sonar analisa Python sem percentual |
| Servidor | SonarQube Community Build 26.11, perfil *Sonar way* (o mesmo, com as mesmas regras ativas, nas duas análises: ver evidências) |

**A declarar:**
- `ui/` e `figma/` estão excluídos como código de terceiros (shadcn e exportação do Figma): **origem a confirmar, e com o professor**.
- `backend/financeiro` está **dentro** da análise. Estar fora do escopo da RFC não tira os riscos de segurança dele.
- A análise é local. O Sonar não substitui a validação no CI do Linux.

## Por que o scanner não monta o repositório inteiro (e como o `node_modules` entrou)

O que foi **observado** e **medido**, e o que **não** foi testado:

| Fato | Evidência |
|---|---|
| Com o repositório inteiro montado, o sensor de Python ficou mais de 9 minutos sem terminar e a análise foi interrompida | log do scanner (sem linha depois de `Sensor Python Sensor`) |
| Naquele momento a thread principal estava em `PackageRootResolver.findBuildConfigFiles`, percorrendo arquivos (`FileTreeWalker`, `lstat`) | dump de threads (`kill -3`) |
| Uma passada por `frontend/node_modules` (68.230 arquivos, 2.494 pastas, 0 links simbólicos) leva ~170 s no bind mount do Windows; por `visao/.venv` (36.252 arquivos), ~120 s | `find` dentro de um contêiner, medido |
| Com `node_modules` montado em `/node_modules`, fora da raiz do projeto, o sensor de Python leva 8 a 20 s e o TypeScript passa a ver 1.025 arquivos no programa (antes 279) | logs das análises |

**Não testado:** `node_modules` sozinho dentro de `/usr/src` (sem o `.venv`), e quantas passadas o sensor de Python faz. Por isso a explicação é "a varredura do sensor de Python sobre árvores grandes, num disco lento, não respeita `exclusions`", e não "o Sonar trava com `node_modules`". O que funciona está medido: manter as árvores grandes fora da raiz do projeto.

A documentação do SonarQube para JavaScript/TypeScript recomenda as dependências instaladas: sem elas os tipos das bibliotecas não resolvem e a inferência fica menos precisa.

## Resultado: antes e depois, na mesma configuração

Para a comparação ser justa, o código original (commit `d938f6d`, sem nenhuma correção desta rodada) foi analisado com a **configuração final**, num projeto à parte. O perfil de regras (hash idêntico), as exclusões e as configurações efetivas são os mesmos nas duas análises (ver evidências).

**A primeira rodada subestimava.** Sem os tipos das bibliotecas, a regra S9383 (promises sem tratamento) só via 17 casos no código original. Com os tipos, vê 111. Os números a citar são os da análise **com tipos**:

| | Original (`d938f6d`) | Atual (`17e7ff0`) |
|---|---|---|
| Achados abertos, **com tipos** | **192** | **0** (+1 aceito) |
| Bugs | 116 | 0 |
| Vulnerabilidades | 6 | 0 (1 aceita) |
| Code smells | 70 | 0 |
| Security hotspots | 0 | 0 |
| Notas (segurança / confiabilidade / manutenibilidade) | E / D / A | A / A / A |
| Linhas de código | 45.202 | 45.319 |
| *Sem tipos (1ª rodada, para registro)* | *97* | *—* |

Cobertura (só frontend): 5,8% na primeira análise, 7,7% agora. O "97 para 1" da primeira rodada **não deve ser citado**: era real, mas medido sem os tipos.

**Como ler o "0".** Zerar não significa que havia 192 defeitos. A maior parte da S9383 (promise sem tratamento) eram chamadas de recarga que já eram seguras; o que mudou foi marcar com `void` que soltar a promessa é intencional, depois de provar que a função chamada não rejeita (ver abaixo). Os defeitos de comportamento que o Sonar **não** via estão na seção seguinte.

## O que foi corrigido

| Achado | Regra | Correção |
|---|---|---|
| URL do banco com senha no fonte (`backend/app/db.py`) | S6698, BLOCKER | `DATABASE_URL` obrigatória (o backend recusa subir sem ela). Teste que falha se a senha voltar ao fonte |
| Senha de sistema fixa, `btoa` chamado de hash e `Math.random()` gerando senha (`authStore.ts`) | S2068, S2245 | Senha fixa e `btoa` removidos (o backend já guarda bcrypt); gerador usa `crypto.getRandomValues`, com teste |
| 17 *promises* sem tratamento (as que a análise sem tipos via) | S9383 | `void` onde a função já trata o erro; `.catch` em `recordAccessLog` |
| 49 rótulos de formulário sem controle associado, mais o do `ModalAlta` | S6853 | `htmlFor`/`id`; grupos de caixas com `role="group"`. No `ModalAlta` o achado parecia falso positivo, mas tinha razão: sem CSS os dois `<span>` do rótulo se emendavam no nome acessível ("AltaO paciente..."). Um espaço explícito resolveu, e um teste confere os nomes acessíveis |
| 10 expressões regulares de custo quadrático | S8786 | Funções lineares (`app/data/texto.ts`), com teste de entrada hostil. Achado extra: a regex de zeros transformava `"100"` em `"1"` |
| 5 elementos clicáveis sem teclado | S6848 | `role="button"` + Enter/Espaço; fundos de modal com `role="presentation"` |
| 6 `autoFocus` | S9379 | Em campos que abrem por ação do usuário, foco por `ref` estável; removido no login e na seleção de clínica |
| `COPY .` no Dockerfile do financeiro | S6470 | Cópia explícita; imagem verificada (50 arquivos idênticos) |
| `sort()` sem comparador (2 dos 3 casos), `editando ? '' : ''`, `@import` fora de ordem | S2871, S3923, S8778 | Corrigidos |

## As 94 promises (S9383) e os 2 `sort()`: o que foi feito, por comportamento

A pergunta para cada chamada foi: *se isso falhar, quem trata o erro e como a tela fica?*

**1. Recargas (93 dos 94 pontos).** As 28 expressões distintas eram `carregar()`, `recarregar()` e `objeto.recarregar()` (43 deles do `useDados`). Foram verificadas assim:
- Todas as funções locais (25 definições) e os dois hooks `useDados` têm `try/catch` sem nenhum `await` ou `throw` fora dele (checado com a API do compilador do TypeScript, não por leitura). **Limite:** uma chamada que lance de forma síncrona fora do `try` não entra nessa checagem.
- O contrato foi **provado por teste forçando a falha** (`useDados.test.tsx`, `contexto.test.tsx`): o erro vira estado, o carregamento termina, `recarregar()` resolve, o dado anterior não some, resposta atrasada é descartada, e `executar` devolve `undefined`/`null` sem mostrar sucesso. Mutação conferida: se o `catch` relança, 3 testes quebram.
- Com isso o `void` (a única mudança nesses 93 pontos) só marca que soltar a promessa é intencional. Quem impede a rejeição é o `catch`.

**2. Defeitos que o Sonar não via (achados ao listar toda função `async` com `await` fora de `try`: 52, das quais 23 foram revisadas uma a uma).** Quatro eram reais:

| Fluxo | Problema | Correção e teste |
|---|---|---|
| Remover lançamento da folha (`HoleriteModal`) | `await api.removerLancamento` num `onClick`, sem catch: se a API recusasse, nenhum aviso | passa por `executar()`; teste força a recusa: aviso de erro, item continua, nenhum sucesso |
| Remover feriado (`Configuracoes`) | idem | idem |
| Encerrar ocorrência (`ModalEncerrarOcorrencia`, RF19/RF20) | `try/finally` sem catch; só os chamadores atuais impediam a rejeição | a falha aparece na janela, que continua aberta com o que foi digitado; 3 testes |
| Confirmar com motivo (`ConfirmarComMotivo`, financeiro) | idem | idem; 3 testes |

Os testes novos, **rodados contra o código anterior, falham** (5 testes e 5 "Unhandled Rejection" nas janelas; 2 e 2 nas remoções) e passam com a correção. Os testes de sucesso passam antes e depois.

**3. As outras 17 funções `async` revisadas já estavam protegidas** por quem as chama: `agir` e `acao` capturam o erro, `CartaoDaQueda.confirmar`, `JanelaMotivo`, `JanelaEncerrar`, `JanelaRevogar`, `FormularioContrato` e `Termo.aceitar` têm `try/catch`, `login` captura e devolve `{success:false}`, `tocarSomDeQueda` e `pedirPermissaoDeNotificacao` capturam por dentro.

**4. `sort()` (S2871).** `BedsRoomsScreen` ordenava strings ISO com `sort().at(-1)` para achar a última ocorrência. Como texto, `12:00+02:00` vem depois de `11:00Z`, embora seja uma hora antes. Passou a comparar o instante (`maisRecente`, `data/tempo.ts`), com teste de fusos diferentes. Os outros dois `sort()` do mesmo achado eram de anos (`Planejamento`) e de textos (`SecaoAmbientes`), já corrigidos antes.

**Ainda sem teste de componente:** os demais fluxos de salvar, dar alta e cadastrar foram revisados por leitura (têm `try/catch` ou passam por `executar`), mas só os quatro acima ganharam teste que força a falha. Dar alta (`ModalAlta`) em particular não tem teste de falha da API.

## Análise de 24/11/2026 (commit `abe8cc5`)

Feita numa cópia limpa do commit que passou no CI (execução #24), com a mesma configuração. Evidências em `docs/evidencias/sonar/2026-11-24-abe8cc5/` (com `MANIFESTO.md` e `SHA256SUMS`).

| Medida | Valor |
|---|---|
| Quality Gate (*Sonar way*) | **aprovado** |
| Cobertura do código novo | **80,6%** (limite 80%): passou com 0,6 ponto de folga |
| Duplicação no código novo | 0,0% |
| Bugs / vulnerabilidades / code smells abertos | 0 / 0 / 0 (1 aceito, abaixo) |
| Notas | A / A / A |
| Cobertura total do projeto no Sonar | 37,0% |
| Linhas de código | 45.534 |

**Como ler:** "gate aprovado" mede só o código novo desde a referência de 19/11; não quer dizer que 80% do projeto está testado. A folga caiu (era 92,8% em 22/11) por causa do Python novo: ele tem testes, rodados no CI, mas o Sonar não recebe cobertura do Python e o conta como não coberto. Os commits de 25/11 e 26/11 **não foram analisados**.

## O que ainda está aberto

Nenhum achado aberto no Sonar. Um aceito:

**Aceito no painel (19/11/2026): `visao/app/avaliacao.py:157`, regra `python:S2245`**

```python
gerador = random.Random(semente)      # linha 154: onde o gerador nasce
...
gerador.shuffle(livres)               # linha 157: a linha que o Sonar aponta
```

- *Classificação neste servidor (consultada na API):* tipo **VULNERABILITY**, impacto SECURITY/MÉDIO, etiqueta `former-hotspot`. A regra já foi *Security Hotspot*; a documentação do SonarQube informa que os hotspots estão sendo migrados para vulnerabilidades. O painel conta 0 *hotspots* nesta instalação, então um critério de gate sobre "hotspots revisados" não captura este caso: o gate deve olhar os *issues* de segurança.
- *Contexto revisado:* `random` só aparece em `avaliacao.py` (o sorteio da divisão e as sementes `random.seed(semente)` e `np.random.seed(semente)`). Tudo que precisa ser imprevisível usa `secrets` (token de acompanhante, token de sensor, código de recuperação, senha provisória) e os identificadores usam `uuid4`.
- *Justificativa:* é a divisão calibração/teste do modelo, que precisa ser **reproduzível e registrável**. Um gerador criptográfico quebraria o requisito. `visao/testes/test_avaliacao.py` exige que a mesma semente dê a mesma divisão e que sementes diferentes deem divisões diferentes.
- *Registro:* status **Aceito** no painel, com esse texto como comentário.

## Quality Gate e "código novo": decisões pendentes

| Ponto | Situação atual | Decisão |
|---|---|---|
| Quality Gate | *Sonar way*. Em 19/11 falhava só por `new_coverage` (27,9% contra 80%); em 24/11 passou (80,6%) | **Em uso: *Sonar way*.** A linha IA não fixa meta de cobertura. Se um dia for trocado, documentar aqui os critérios (bugs e vulnerabilidades novos, duplicação; *hotspots* não, ver acima) e o motivo |
| Definição de código novo | `PREVIOUS_VERSION` (herdada do padrão do servidor); sem `sonar.projectVersion`; referência em 19/11/2026 | **Pendente.** Definir a política de versões (uma por entrega) antes da análise final |
| `sonar.qualitygate.wait=true` | Ligado: o scanner sai com código 3 quando o gate falha | Feito |
| Exclusões `ui/` e `figma/` | Tratadas como código de terceiros | **Confirmar a origem e com o professor** |
| `backend/financeiro` na análise | Incluído | **Confirmar com o professor** |

## Evidências guardadas

Pasta local `docs/evidencias/sonar/2026-11-19/` (o `docs/` não vai para o Git; copiar para onde a entrega pedir). O arquivo `MANIFESTO.md` dela lista cada item, os commits e os hashes. Em resumo:

- Commits analisados: original `d938f6d`; atual `17e7ff0` (a árvore de trabalho estava limpa, com exceção de uma pasta de configuração local não rastreada).
- Configuração: `sonar-project.properties` das duas análises. A configuração efetiva (sem comentários) é idêntica; só os comentários mudaram.
- Perfis de qualidade das duas análises (hash idêntico, 232 regras ativas em Python, 199 em TypeScript, 30 em Secrets, 18 em Docker), medidas, estado do gate e a lista dos achados de cada análise, com e sem tipos.
- Logs do scanner, sem tokens (conferido), com as linhas de exclusões e de tsconfig.

**Lacunas conhecidas:** o log de um experimento intermediário (código atual com tipos, antes da mudança do compose) não foi guardado; o log da análise final o substitui, no mesmo código. Alguns endpoints da API (histórico de análises, definição do gate atribuído) negam acesso ao token de análise e não foram exportados.

## Plano para a senha do banco do Sonar (não executado)

O compose usa `sonar` como senha padrão do banco do próprio Sonar (`${SONAR_DB_PASSWORD:-sonar}`), enquanto o banco da aplicação exige senha. O banco do Sonar não publica porta (só o compose o alcança), então o risco é baixo, mas a política devia ser a mesma. A troca **não exige apagar o volume** (`medsignal-sonar-db`). Plano, a executar só depois de aprovado:

1. **Backup antes de tudo.** `docker compose stop sonarqube` (o `sonar-db` segue no ar). Dump lógico `pg_dump -Fc` por `docker compose exec -T` (conexão pelo socket local, sem senha na linha de comando), gravado fora do repositório. Conferir o dump com `pg_restore --list`. Como segunda rede de segurança, parar também o `sonar-db` e copiar o volume para um `.tgz` fora do repositório.
2. **Senha nova** gerada ao acaso, com 24 ou mais caracteres, **sem imprimi-la** em lugar nenhum.
3. **Aplicar na role** `sonar` com `ALTER ROLE ... PASSWORD` enviado pela **entrada padrão** do `psql` (a entrada padrão não aparece na lista de processos). Antes, conferir `SHOW log_statement` (esperado `none`), para o servidor não registrar o comando.
4. **Gravar no `.env`** (`SONAR_DB_PASSWORD=`) por script, sem eco, e trocar no compose `${SONAR_DB_PASSWORD:-sonar}` por `${SONAR_DB_PASSWORD:?defina SONAR_DB_PASSWORD no .env}`, como em `POSTGRES_PASSWORD`. A variável `POSTGRES_PASSWORD` do contêiner do banco só vale na criação do volume, então o passo 3 é o que muda a senha de fato.
5. **Verificar:** `docker compose up -d sonarqube`; `/api/system/status` em `UP`; os projetos e as contagens de achados iguais às de antes; uma análise completa.
6. **Recuperação se algo falhar:** parar o `sonarqube`; devolver a senha anterior (`sonar`, valor público, nada secreto) com `ALTER ROLE`; se os dados tiverem se corrompido, criar um volume novo e restaurar o dump com `pg_restore`, ou desempacotar a cópia do volume.
7. **Limite:** variáveis de ambiente de contêiner (`SONAR_JDBC_PASSWORD`) aparecem em `docker inspect` para quem tem acesso ao Docker. Isso não muda com a troca e vale para o banco da aplicação também.
