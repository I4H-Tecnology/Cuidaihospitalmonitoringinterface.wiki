# Arquitetura

Referência: RFC seção 5.1 (Diagrama C4), 5.3 (Principais Componentes) e 5.4 (Stack Tecnológica). Como isso fica na VPS: [[Implantação e CI/CD|Implantacao-e-CI-CD]].

## C4 nível 2 em texto

Quatro contêineres, cada um com um processo próprio:

```
 Enfermagem / Administrador
          │  navegador
          ▼
 ┌─────────────────────┐   REST + WebSocket   ┌──────────────────────┐
 │  Frontend            │ ───────────────────▶ │  API Backend          │
 │  React + Vite + TS   │ ◀─────────────────── │  Python + FastAPI     │
 │  (nginx em produção) │      alertas         │  JWT · RBAC · WS      │
 └─────────┬───────────┘                      └──────────┬───────────┘
           │ MJPEG + JSON (/stream, /estado, /health)     │ SQL
           ▼                                              ▼
 ┌─────────────────────┐   REST (login, contexto,  ┌──────────────────────┐
 │  Serviço de visão    │   ping, ocorrência)       │  PostgreSQL 16        │
 │  YOLOv8n + MediaPipe │ ─────────────────────────▶│  12 entidades do DER  │
 │  + camada de regras  │                           └──────────────────────┘
 └─────────┬───────────┘
           │ clipes .mp4 (pasta compartilhada, retenção 24 h; até 30 dias só em modo de teste)
           ▼
   câmera IP (RTSP) · webcam (só em modo de teste) · arquivo de vídeo
```

### Por que a visão é um contêiner separado

A RFC (5.1) modela o serviço de visão fora da API "dado o peso de suas dependências (OpenCV, MediaPipe, YOLOv8) e a possibilidade de escalá-lo de forma independente". Na prática apareceu um terceiro motivo: no Windows, contêiner não enxerga webcam. Com câmera IP o serviço roda no Docker; com webcam, nativo. O código é o mesmo nos dois casos, muda só como o processo sobe. Ver [[Como rodar]].

## O que cada contêiner faz

### Frontend (`frontend/`)

React 18, TypeScript, Vite, Tailwind, Vitest. Um único SPA com o dashboard web e uma simulação do app da enfermagem (`MobileApp.tsx`). Todas as telas do menu leem da API: dashboard (pacientes, câmeras e ocorrências reais), monitoramento com câmera ao vivo, central de alertas com o ciclo de atendimento, ambientes monitorados, pacientes, prontuário (com evoluções, linha do tempo, alergias e riscos e acompanhantes por paciente) e as três visões da clínica inteira das mesmas informações, usuários, permissões, configurações e saúde do sistema. Vieram depois: compras e contratos (25/10/2026), CRM e operacional (26/10/2026) e o portal da família em `/familia`, público e fora do login da equipe, que o acompanhante abre pelo QR Code. A tela "App Paciente" (lista dos acessos da família de toda a clínica) saiu do projeto em 26/11/2026; o acesso continua sendo criado e revogado na aba Acompanhantes do prontuário.

Os perfis da banca (VISITOR, só leitura, e TCC, que opera) abrem só as telas da RFC; o TCC abre também a Saúde do Sistema. Esse filtro só **esconde** a tela (`frontend/src/app/data/rbac.ts`): o que protege o dado é a permissão do módulo, conferida na API. Em modo de teste, uma faixa "MODO DE TESTE" aparece em todas as telas, inclusive antes do login; ela pergunta o modo à API (`GET /api/modo-de-teste`) em vez de depender de uma variável gravada no build. As telas de gestão hospitalar ampla (financeiro, RH, estoque, agendamento, relatórios genéricos) foram **removidas** em 13/09/2026: eram de outro produto, sem dado nenhum por trás, e estão fora do MVP pela RFC 2.6. O prontuário fica como visão de produto, marcado como tal na própria tela. O **financeiro** voltou em 26/09/2026 como módulo à parte (`src/modulos/financeiro`, carregado sob demanda), com dado real: contas a pagar e a receber, caixa, conciliação, folha, capital, orçamento e relatórios.

O vídeo ao vivo chega por MJPEG num `<img>` comum, e o estado da detecção por polling de `/estado`. Os alertas chegam por WebSocket, com polling lento de 20 s como rede de segurança (`frontend/src/app/data/useAlertas.ts`).

### API Backend (`backend/`)

FastAPI sobre o Postgres do compose. Nasceu como "andaime" para destravar o login, e alguns comentários antigos (`main.py`, `db.py`) ainda o descrevem assim; hoje é o backend que roda em produção e implementa autenticação com JWT, RBAC conferido no servidor, cadastro de câmeras e ambientes, ingestão de ocorrências com deduplicação, alertas por WebSocket, ciclo de atendimento, clipes de evidência, o endpoint de saúde, o modo de teste e os registros de ensaio. Acompanhantes (RF25 a RF28) têm criação, listagem por paciente e revogação pela clínica em `rotas/acompanhantes.py`; desde 26/10/2026 o acompanhante também entra pelo QR Code em `rotas/familia.py`, aceita o termo de confidencialidade (RF27, RN04) e vê o vídeo de uma câmera só, a do ambiente do paciente vinculado (RN06).

Cada domínio mora em `backend/app/rotas/`; o que mais de um domínio usa fica em `comum.py`. O `main.py` só monta a aplicação.

O módulo financeiro é um pacote à parte, `backend/financeiro`, com schema próprio no mesmo Postgres (`financeiro.*`) e migrações próprias, aplicadas na subida da API. Entra por um único arquivo, `app/integracao_financeiro.py`, que traduz o usuário do token e o RBAC do MedSignal para o módulo. O mesmo pacote sobe sozinho como serviço (`docker compose --profile financeiro-servico`) para sistemas que não são Python. Ver [[Decisões técnicas|Decisoes-tecnicas]], item 19.

### Serviço de visão (`visao/`)

Captura, detecção de pessoa, estimativa de pose, extração de features, camada de regras, publicação da ocorrência, clipe de evidência e o servidor HTTP que o frontend consome. Detalhado em [[Serviço de visão|Servico-de-visao]].

### Banco (`db/`)

PostgreSQL 16 com as 12 entidades do DER e as tabelas que vieram depois (prontuário, compras e contratos, CRM, operacional, sensores): 35 no total, todas em `db/init/01_schema.sql`. As regras de negócio da RFC 2.5 estão codificadas como constraints. Detalhado em [[Modelo de dados]].

## Como os contêineres conversam

| De | Para | Como | Por quê assim |
|---|---|---|---|
| Frontend | API | REST com `Authorization: Bearer` | toda rota protegida exige o token do login (RNF01) |
| API | Frontend | WebSocket `/api/ws/alertas`, autenticado pela primeira mensagem | alerta em até 5 s (RNF07, RNF08); token fora da URL para não vazar em log e histórico |
| Frontend | Visão | `GET /stream` (MJPEG), `/estado`, `/health` | sem WebRTC e sem biblioteca; o navegador exibe MJPEG num `<img>`. Em produção passa pelo Caddy em `/visao/stream` e `/visao/estado`; `/health` não é exposto |
| Visão | API | login como usuário de serviço, `GET /api/cameras/{id}/contexto`, `POST .../ping`, `POST /api/ocorrencias` | reaproveita a autenticação humana em vez de inventar um token de máquina |
| Visão | API | pasta `visao/dados/clipes` montada no contêiner da API | a API serve o clipe com autenticação; o arquivo nunca sai por rota aberta |

## Stack

React 18 · TypeScript · Vite · Tailwind CSS 4 · Vitest · Python 3.12 · FastAPI · psycopg 3 · PyJWT · PostgreSQL 16 · OpenCV · YOLOv8n (ultralytics 8.3.55) com ByteTrack · MediaPipe Pose · Docker · Nginx · Caddy · GitHub Actions · Semgrep · Bandit · SonarQube (local) · Dozzle.

Licença a observar: o `ultralytics` é AGPL-3.0, e o repositório é público e ainda não declara licença.

É a stack da RFC 5.4, com uma diferença de estágio: a RFC descreve o serviço de visão como "previsto como prova de conceito"; ele está implementado e integrado. Ver [[Serviço de visão|Servico-de-visao]].
