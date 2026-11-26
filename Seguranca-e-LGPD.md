# Segurança e LGPD

Referência: RFC seção 6.1 (Privacidade e LGPD), RNF01 a RNF06, RNF18, RNF19, RN01 a RN09.

## Autenticação: JWT emitido no login

Toda rota protegida exige `Authorization: Bearer` com o token que `POST /api/auth/login` emite (RNF01, RN01). O token carrega usuário, clínica e papel, vale 8 horas (`TOKEN_HORAS`) e é assinado com `SECRET_KEY`, que **não tem valor padrão**: chave com padrão é chave publicada, e o backend se recusa a subir sem ela. Código em `backend/app/seguranca.py`.

O servidor não confia só no que o token diz: relê o usuário no banco a cada chamada. Sem isso, uma conta desativada ou rebaixada seguiria com o acesso antigo até o token expirar.

**Senha.** Hash bcrypt gerado pelo `pgcrypto` dentro do Postgres. Usuário inexistente e senha errada devolvem a mesma mensagem, para não entregar a existência da conta. Cinco tentativas erradas bloqueiam pelo tempo da política.

**Limitação assumida.** O token fica em `localStorage` por compatibilidade com o resto do frontend; o correto é cookie `httpOnly`, imune a XSS, e a troca não foi feita. Está documentado em `frontend/src/app/data/api.ts`. Sem refresh token, sem revogação (logout só descarta no cliente) e sem rate limit no login.

**Recuperação de senha.** Ainda não há envio de e-mail, então o código de 6 dígitos só volta na resposta da API quando `MEDSIGNAL_AMBIENTE=dev`. O padrão é `producao`: esquecer a variável fecha a porta, não abre. O código expira em 10 minutos, é de uso único e é invalidado depois de 5 erros, para o milhão de combinações não ser tentável à força bruta. Os três pontos vieram da revisão de código do PR #2.

## Autorização: RBAC conferido no servidor

A permissão é conferida na API contra o perfil gravado no banco (RNF02, RF04, RN02). O que o cliente acha que pode fazer é irrelevante: `exigir_permissao(modulo, acao)` lê `perfil.permissoes` e devolve 403 se a ação não estiver liberada. O frontend também tem o mapa tela → módulo (`frontend/src/app/data/rbac.ts`), mas ali é conveniência de interface, não controle.

Perfis e módulos em [[Modelo de dados]]. Os perfis da banca (VISITOR e TCC) também têm um filtro de telas no frontend, que só esconde: a proteção continua sendo o módulo na API. A conta de máquina do serviço de visão tem perfil SYSTEM com `monitoring: create` e sem `edit`: pode reportar queda, não pode mexer no parque de câmeras. Se a credencial vazar, o estrago possível é criar alerta falso.

Editar as permissões de um perfil grava só na linha da própria clínica. Se a clínica ainda não tem uma, ela nasce como cópia do perfil global (`clinica_id` nulo), que é o modelo compartilhado e não muda por edição de uma clínica. A leitura já preferia a linha da clínica, então a cópia vale sozinha. Efeito colateral: depois disso, reaplicar `02_perfis.sql` não altera aquela clínica, porque o override tem prioridade.

## Isolamento por clínica

O tenant sai do token, nunca do parâmetro. `exigir_tenant` compara o `tenantId` pedido com o do token e devolve **404**, não 403: confirmar que a outra clínica existe já é informação. A mesma resposta vale para "não existe" e "é de outra clínica" em câmeras, ocorrências e clipes.

O WebSocket de alertas autentica pela **primeira mensagem**, não pela query string: token na URL acaba no log de acesso do servidor, no histórico do navegador e no cabeçalho Referer. O tenant do canal também sai do token.

## Retenção de vídeo: 24 horas (30 dias só em modo de teste)

RNF05, RN08 e RN09, com a RFC 6.1: imagens e vídeos ficam no máximo 24 horas e são excluídos automaticamente, mantendo só os dados essenciais da ocorrência.

**Exceção deliberada:** com `MEDSIGNAL_MODO_TESTE=true` (demonstração, sem paciente real) o teto sobe para 30 dias, configurável por `CLIPES_RETENCAO_HORAS` na API e `VISAO_CLIPES_RETENCAO_HORAS` na visão. Fora do modo de teste, pedir mais de 24 h volta a 24 h na API e é recusado na visão. O modo de teste é sempre visível pela faixa no painel. Ver [[Decisões técnicas|Decisoes-tecnicas]], item 20.

Como está implementado:

- O serviço de visão grava um clipe de 10 s por ocorrência, com os quadros anotados, em `visao/dados/clipes/`. Não grava fluxo contínuo.
- O expurgo roda no boot e de hora em hora, no serviço de visão **e** na API, para a retenção valer mesmo com um dos dois fora do ar.
- A API serve o clipe em `GET /api/ocorrencias/{id}/clipe` só para usuário autenticado da clínica dona: 401 sem token, 404 de outra clínica. O frontend busca o vídeo com o token e o exibe por URL de objeto; a tag `<video>` nunca aponta para uma rota aberta.
- Depois do prazo a rota devolve 404 e a ocorrência continua no histórico (RNF18). A tela diz "vídeo expurgado", não "erro".
- Clipes, vídeos, cache de features e o pacote dos registros de ensaio (vídeos e manifesto) estão no `.gitignore`: são imagens de pessoas, e imagem de pessoa não entra em repositório.

## O que o repositório nunca contém

- `.env` (só `.env.example`, com campos vazios). `SECRET_KEY` e `POSTGRES_PASSWORD` não têm padrão.
- Senha de usuário: o seed não cria usuários; o primeiro administrador e a conta de serviço vêm de scripts que geram o hash no banco.
- Vídeo ou imagem de pessoa: pastas ignoradas; o único frame versionado é uma amostra de diagnóstico da webcam.
- Dados pessoais reais: o seed e o roteiro de demonstração têm só pacientes fictícios, e os testes dos registros de ensaio usam ids e horários fictícios.

## Trilha de auditoria

`log_acesso` registra ação, resultado, IP e agente, de um profissional ou de um acompanhante, nunca de nenhum dos dois (RNF06, RF29). A API grava e expõe a trilha em `/api/access-logs`. O encerramento de ocorrência como falso positivo é registrado em log para realimentar a análise da IA (RN14): é a única fonte de rótulo vinda da operação real.

## Acesso do acompanhante (RF25 a RF28) e HTTPS (RNF03)

O acesso do acompanhante (RF25 a RF28, RN03 a RN07) tem o lado da clínica pronto: criar, listar por paciente e revogar em `rotas/acompanhantes.py`, pela aba Acompanhantes do prontuário (módulo de permissão `companions`: admin e gestor liberam, enfermagem vê; a lista da clínica inteira saiu com a tela App Paciente em 26/11/2026), com o token do QR Code guardado como hash bcrypt e devolvido em claro uma única vez na criação; a revogação automática na alta continua em `rotas/pacientes.py`. O lado do acompanhante existe desde 26/10/2026, em `rotas/familia.py` (cliente em `frontend/src/app/data/familia.ts`): o token do QR Code vira uma sessão em `/api/familia/entrar`; sem o aceite do termo de confidencialidade não há vídeo (RF27, RN04), e o aceite grava versão, data e IP em `termo_confidencialidade`; o vídeo é o de uma câmera só, a do ambiente do paciente vinculado (RN06). **Limite desta página:** as rotas do portal no backend não têm teste automatizado (o portal tem teste de componente no frontend, `PortalFamilia.test.tsx`), e o fluxo ponta a ponta não foi reverificado. HTTPS (RNF03) é do proxy: na VPS, o Caddy emite o certificado e só ele publica porta; o compose local roda em HTTP.

## Visibilidade do repositório

O repositório é **público**. Por isso a regra de nunca versionar `.env`, senha, vídeo ou dado pessoal real deixou de ser só boa prática: qualquer coisa commitada está publicada. Antes de cada commit, o diff é revisado contra segredos e dados reais. Ver [[Decisões técnicas|Decisoes-tecnicas]], item 17.

## Produção

Na VPS, só o Caddy publica porta (80 e 443); banco e API ficam na rede interna do Docker. O Dozzle (`/logs`) exige login. `/visao/stream` e `/visao/estado` são públicos, sem login: mostram um arquivo de vídeo gravado (`demo.mp4`, clipes do conjunto público UR Fall), não câmera de paciente, e deixariam de poder ser públicos com câmera real. Ver [[Implantação e CI/CD|Implantacao-e-CI-CD]].

## Princípio operacional

O sistema não emite diagnóstico médico (RN16) e não substitui a verificação presencial da enfermagem (RN17, RN18). O alerta é de risco operacional, e a classificação final do que aconteceu é sempre humana (RF20).
