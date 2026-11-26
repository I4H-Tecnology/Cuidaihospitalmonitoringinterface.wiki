# MedSignal

Detecção de quedas de pacientes idosos em clínicas de repouso por visão computacional. Uma câmera observa o ambiente; o serviço de visão acompanha postura e movimentação; ao identificar uma possível queda, registra a ocorrência e dispara o alerta no painel em até 5 segundos. A enfermagem dá ciência, atende e encerra a ocorrência classificando o que aconteceu.

Projeto de Portfólio de Engenharia de Software, Centro Universitário Católica de Santa Catarina. Linha principal: **Projetos com IA (Visão Computacional)**. A especificação é a RFC `docs/_cRFC_MedSignal_N3.pdf`; cada página desta Wiki cita a seção da RFC que a motiva.

> O repositório mantém o nome original `Cuidaihospitalmonitoringinterface` para preservar o histórico. O produto foi renomeado de CuidAI para MedSignal na v1.0 da RFC (seção 5.6). O repositório é **público**, em `I4H-Tecnology/Cuidaihospitalmonitoringinterface`, como pedem a seção 5.6 e o RNF20 da RFC. Ver [[Decisões técnicas|Decisoes-tecnicas]], item 17.

## Mapa da Wiki

| Página | O que responde |
|---|---|
| [[Arquitetura]] | Os contêineres do C4 nível 2, o que cada um faz, como conversam e como ficam em produção |
| [[Modelo de dados]] | As 12 entidades do DER, as tabelas que vieram depois e as regras de negócio que viraram constraint |
| [[Serviço de visão|Servico-de-visao]] | O pipeline de sete etapas, as cinco features, os sete limiares e a máquina de estados |
| [[Validação do modelo|Validacao-do-modelo]] | Metodologia, o que foi medido no UR Fall e **o que ainda não foi medido** |
| [[Segurança e LGPD|Seguranca-e-LGPD]] | JWT, RBAC no servidor, isolamento por clínica, retenção dos clipes, trilha de auditoria |
| [[Como rodar]] | Docker, serviço de visão nativo, variáveis do `.env`, bateria de verificação |
| [[Implantação e CI/CD|Implantacao-e-CI-CD]] | O pipeline do GitHub Actions, a VPS, o Caddy e o que ainda não rodou |
| [[Observabilidade]] | `/api/saude`, `/health` da visão, log estruturado, Dozzle, tela Saúde do Sistema |
| [[Qualidade de código|Qualidade-de-codigo]] | SonarQube local: como reproduzir, antes e depois, o gate e os achados restantes |
| [[Decisões técnicas|Decisoes-tecnicas]] | As escolhas que o projeto precisa defender, com a seção da RFC de cada uma |

## Estado do projeto (26/11/2026)

| Frente | Situação |
|---|---|
| Frontend (dashboard web e app da enfermagem) | funcional; todas as telas do menu leem da API. Perfis da banca (VISITOR e TCC) só abrem as telas da RFC; o TCC abre também a Saúde do Sistema. A tela "App Paciente" saiu do projeto em 26/11/2026 |
| API (FastAPI) | login com JWT, RBAC no servidor, câmeras, clínica, ocorrências, alertas por WebSocket, clipes, acompanhantes e portal da família, prontuário, saúde, modo de teste e registros de ensaio |
| Serviço de visão | pipeline completo, reconexão automática, clipe de evidência com expurgo (24 h; até 30 dias só em modo de teste), `/health` |
| Validação da IA | **recall da RFC não medido.** Avaliado no conjunto público UR Fall em 16/11/2026 (commit `f64c1b2`): 0% de recall no teste; nenhuma avaliação nova depois disso. As gravações próprias que a RFC define ainda não foram feitas. Ver [[Validação do modelo|Validacao-do-modelo]] |
| CI | GitHub Actions com 5 jobs de teste e análise; verde na branch de trabalho (execução #28, 26/11). Os pushes na `main` desde 27/08 falharam; a correção está no PR #3 |
| CD | job `publicar` pronto, **nunca executado**. A VPS (`https://medsignal.tech`) foi publicada à mão em 24/11. Ver [[Implantação e CI/CD|Implantacao-e-CI-CD]] |
| Análise estática | Semgrep, Bandit, `pip-audit` e `npm audit` no CI, a cada push; SonarQube local com gate aprovado na análise de 24/11/2026 (commit `abe8cc5`). Os commits de 25 e 26/11 passaram no CI, mas **não** foram analisados no Sonar |
| Observabilidade | `/api/saude`, `/health` da visão, log estruturado, Dozzle e tela Saúde do Sistema |
| Wiki | esta; publicada na Wiki do GitHub em 26/11/2026, com edição restrita a quem tem acesso de escrita |

## Onde está o código

O desenvolvimento recente está na branch `trabalho-pendente-2026-10`, que entra na `qa` pelo PR #3 (rascunho). A `main` está em 27/10/2026. Os links desta Wiki apontam para a `qa`; até o PR ser mesclado, o que foi feito depois de 27/10 só aparece na branch de trabalho. A raiz do repositório tem `README.md` com a estrutura de pastas; cada serviço tem o próprio README (`frontend/`, `backend/`, `visao/`, `deploy/`).

A Wiki explica **por quê**. O código mostra **como**. Quando os dois divergirem, o código é a verdade e esta página está desatualizada: abra um issue.
