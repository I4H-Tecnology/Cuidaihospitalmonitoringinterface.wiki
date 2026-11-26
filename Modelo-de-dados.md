# Modelo de dados

Referência: RFC seção 5.2 (Modelo de Dados, 12 entidades) e 2.5 (Regras de Negócio). O esquema está em `db/init/01_schema.sql`, com 35 tabelas em 26/11/2026: as 12 do DER e 23 que vieram depois (abaixo). Cada constraint cita em comentário a regra que implementa.

## Princípio: a regra vive no banco, não só na aplicação

O banco recusa dado inválido mesmo que a API esqueça de validar. Não é redundância: a API pode ser reescrita, e o esquema é o que sobrevive. Uma regra que só existe no código da API some junto com ele.

## As 12 entidades

| Entidade | O que é | Regras que ela carrega |
|---|---|---|
| `clinica` | o tenant; tudo abaixo é escopado por ela | slug validado por regex; é o identificador que o frontend usa na URL. `telefone` e `email` (13/09/2026) são o contato editável em Configurações; `ativa` e `cnpj` não são editáveis pela tela |
| `perfil` | RBAC, permissões em JSONB (módulo → ações) | perfil global tem `clinica_id` nulo; índice único trata nulo como valor para não duplicar nome |
| `usuario` | profissional do sistema | RN01; e-mail e login únicos **dentro** da clínica, case-insensitive; `senha_hash` nunca reversível; bloqueio por tentativas |
| `ambiente` | quarto, corredor, sala | nome único por clínica; tipo restrito por CHECK |
| `camera` | dispositivo de captura | RN15; `ultimo_ping` é o que decide "conectada" (ver abaixo) |
| `paciente` | idoso monitorado | alta sem data, ou anterior à admissão, é recusada. `historico_medico` e `medico_responsavel` (13/09/2026) são texto livre da admissão |
| `ocorrencia` | evento detectado pela IA | RN10 (tipos de evento), RN11 (os cinco status, nada além), RN14; `confianca` entre 0 e 1; encerrada exige `encerrada_em` |
| `alerta` | notificação da ocorrência, 1:1 | UNIQUE em `ocorrencia_id` é o que faz o 1:1 valer no banco; RN12: `ciente` exige `ciencia_em` |
| `atendimento` | resposta do profissional | RN13, RN17; fim nunca antes do início |
| `acompanhante` | familiar autorizado | RN05 a RN07: exatamente um paciente, token individual (guardar como hash), `expira_em` obrigatório, some com o paciente. `ultimo_acesso_em` (25/10/2026) é gravado pelo portal da família |
| `termo_confidencialidade` | aceite do acompanhante | RN04; guarda versão, instante e IP do aceite |
| `log_acesso` | trilha de auditoria | RNF06, RF29; um registro é de um profissional **ou** de um acompanhante, nunca dos dois nem de nenhum |

Toda tabela com `updated_at` usa o mesmo gatilho `set_updated_at()`.

## Três entidades além do DER (13/09/2026)

| Entidade | O que é | Regras |
|---|---|---|
| `evolucao` | nota de evolução clínica, com autor | sem UPDATE nem DELETE (nem rota): nota errada leva nota nova; autor com `ON DELETE RESTRICT` |
| `risco_paciente` | alergia ou risco, com gravidade | inativa-se (`ativo` / `inativado_em`, constraint de coerência), não se edita nem se apaga |
| `prescricao` | medicamento receitado, posologia e quem receitou (texto: pode ser médico de fora) | suspende-se com a mesma constraint de coerência; sem UPDATE nem DELETE |

As três entraram por decisão de produto, depois da entrega avaliada: a RFC 2.6 ainda lista evolução, linha do tempo clínica e medicação como fora do MVP, e isso fica para errata na próxima revisão. Ver [[Decisões técnicas|Decisoes-tecnicas]], item 18. Em banco existente, `db/scripts/2026-09-13-prontuario-evolucao-risco.sql` cria as duas primeiras e `db/scripts/2026-09-13-prontuario-admissao.sql` cria a prescrição e as colunas novas do paciente, sem recriar o volume.

## As outras tabelas que vieram depois (25 e 26/10/2026)

| Grupo | Tabelas | Tela |
|---|---|---|
| Administração | `contrato`, `pedido_compra`, `item_pedido_compra` | Compras e Contratos |
| Operacional | `movimentacao_paciente`, `escala_turno`, `checklist_modelo`, `checklist_execucao` | internações, altas e transferências, escalas, checklists |
| Monitoramento | `avaliacao_risco_queda`, `sensor`, `sensor_leitura` | escore de risco (Morse), sensores |
| CRM | `agendamento`, `lembrete`, `lembrete_conclusao`, `mensagem`, `chatbot_resposta`, `chatbot_pergunta`, `comunicacao_exame`, `resposta_satisfacao`, `campanha`, `campanha_participante` | agenda, mensagens com a família, respostas automáticas, exames, satisfação, campanhas |

Todas estão fora do escopo da RFC (seção 2.6) e entraram por decisão de produto. Em banco que já existia: `db/scripts/2026-10-25-app-paciente-compras-contratos.sql` e `db/scripts/2026-10-26-telas-do-menu.sql`. **Registros de ensaio** (ver [[Decisões técnicas|Decisoes-tecnicas]], item 21) não têm tabela própria: são ocorrências comuns, marcadas pela chave de evento `ensaio:<id>`, e as estatísticas as excluem por essa marca.

## O schema `financeiro` (26/09/2026)

O módulo financeiro (`backend/financeiro`) vive num schema próprio do mesmo Postgres, criado e atualizado pela própria API na subida (migrações versionadas em `backend/financeiro/migracoes`, com checksum). Não referencia nenhuma tabela do MedSignal: a clínica entra como `organizacao.chave_externa` (o id dela), e é isso que permite usar o mesmo módulo em outro sistema.

| Grupo de tabelas | Tabelas | Regras que o banco garante |
|---|---|---|
| Base | `organizacao`, `conta`, `categoria`, `centro_custo`, `pessoa`, `feriado` | toda referência é pela dupla `(organizacao_id, id)`: dado de uma empresa não aponta para o de outra |
| Contas a pagar e a receber | `titulo`, `parcela`, `rateio`, `baixa`, `movimento`, `recorrencia` | parcelas e rateio somam o valor do título (conferido no COMMIT); parcela não recebe mais do que vale; `valor_pago` e `status` da parcela são mantidos por gatilho; o saldo da conta é a soma dos movimentos |
| Pessoal | `colaborador`, `rubrica`, `colaborador_rubrica`, `tabela_fiscal`, `folha`, `holerite`, `holerite_item` | tabela de imposto versionada por vigência e com a norma de origem obrigatória; uma folha por competência e tipo |
| Capital | `socio`, `emprestimo`, `ativo` | contratos; o dinheiro deles passa por títulos e baixas como qualquer outro |
| Planejamento e banco | `orcamento`, `extrato_importacao`, `extrato_linha` | linha de extrato única por conta (reimportar não duplica); um movimento concilia com uma linha só |
| Controle | `auditoria`, `migracao` | auditoria preenchida por gatilho, com autor e motivo da transação |

Período fechado (`organizacao.fechado_ate`) é gatilho: movimento, baixa, título e rateio daquele período não entram, não mudam e não saem. Detalhes e motivos em `backend/financeiro/README.md` e em [[Decisões técnicas|Decisoes-tecnicas]], item 19.

## Três decisões que valem explicar

**"Conectada" não é uma coluna.** `camera.status` existe, mas o painel não lê dela: deriva de `ultimo_ping > now() - 90 s` na consulta (`backend/app/rotas/cameras.py`). Uma coluna de status precisa de alguém para escrevê-la quando o dispositivo cai, e câmera que cai não avisa. Derivar do último sinal de vida torna o dado verdadeiro por construção, sem job de varredura. O serviço de visão só pinga enquanto há quadro capturado, então a câmera morta aparece desconectada em até 90 s. Ver [[Decisões técnicas|Decisoes-tecnicas]].

**Vídeo não entra no banco.** Pela RN08, RN09 e RNF05, imagens e vídeos ficam no máximo 24 h (até 30 dias só em modo de teste) e depois somem, ficando só os dados da ocorrência (RNF18). Esse dado vive em disco, no serviço de visão, com expurgo próprio; a `ocorrencia` guarda o registro permanente. Ver [[Segurança e LGPD|Seguranca-e-LGPD]].

**Duas tabelas fora do DER e fora de `db/init/`.** A API cria `stub_politica_seguranca` (política de senha) e `stub_evento_publicado` (chave de idempotência da ocorrência) na subida, com o prefixo `stub_` de propósito: são necessidades do backend atual que a RFC não modelou, e ficam fora de `db/init/` para o esquema continuar espelhando o diagrama. Se a API for reescrita, decide-se onde isso mora.

## Perfis e permissões

`db/init/02_perfis.sql` cria os perfis globais com a matriz por módulo, nos 17 módulos que têm tela (os mesmos de `backend/app/comum.py:MODULOS`), sempre com os negados presentes:

| Perfil | Para quê |
|---|---|
| ADMIN | administra a clínica (RN02, RN03) |
| MANAGER | indicadores e histórico; libera acesso de acompanhante (RN03) |
| NURSE | recebe o alerta, atende e encerra (RF17 a RF20, RN13) |
| VISITOR | banca do TCC, **só leitura**, só as telas da RFC |
| TCC | banca do TCC **operando**: as telas da RFC mais a Saúde do Sistema, com escrita só onde a RFC pede (alertas, pacientes, câmeras) |

O SYSTEM, da conta de máquina da visão, nasce em `db/scripts/criar-servico-visao.sql`. Em `clinical_logs`, NURSE e ADMIN criam (o ADMIN admite o paciente com alergias e medicações), MANAGER só lê. Desde 26/11/2026, VISITOR e TCC não recebem `companions` no seed: a única tela deles que usava o módulo era a App Paciente, retirada. É idempotente: serve de init num volume novo e de reparo num banco existente, mas **reaplicar sobrescreve** as permissões editadas pela tela, e por isso o `atualizar.sh` da VPS não o roda. Duas regras que o arquivo existe para respeitar: o nome do perfil precisa estar na união `Role` do frontend, e o formato é `{"modulo": {"view": true, ...}}`, que é o que `exigir_permissao` lê no servidor. Os módulos fora do MVP (RFC 2.6) não são concedidos a ninguém.

## Seed

`db/init/03_seed.sql` cria uma clínica de demonstração com quatro ambientes, uma câmera por ambiente e um paciente fictício; `db/scripts/demo-apresentacao.sql` acrescenta pacientes fictícios para a apresentação. **Não cria usuários**: senha exige hash real gerado pelo backend, e credencial versionada não entra no repositório. O primeiro administrador vem de `db/scripts/criar-admin.sql`; a conta de máquina do serviço de visão, de `db/scripts/criar-servico-visao.sql`.
