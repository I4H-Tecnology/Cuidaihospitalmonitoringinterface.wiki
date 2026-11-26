# Decisões técnicas

As escolhas que o projeto precisa defender, cada uma com a seção da RFC que a motiva e com o lugar do código onde ela está. É a página da prova de autoria.

## 1. Camada de regras, não rede neural

**RFC 5.5**: "camada de regras / classificador leve" sobre modelos pré-treinados.

Três razões, e as três valem sozinhas. A RFC já decidiu isso, e mudar agora exigiria emendar um documento entregue. Cada um dos sete limiares é defensável em voz alta com uma frase (ver [[Serviço de visão|Servico-de-visao]]); num LSTM seriam pesos que ninguém inspeciona. E "resultados aleatórios ou não replicáveis" reprova direto nesta linha: uma rede treinada em 20 vídeos encenados teria variância alta, e a camada de regras dá o mesmo resultado toda vez.

O trade-off é assumido: a direction lista "modelo próprio" como diferencial, e o projeto abre mão dele em troca de replicabilidade e explicabilidade. Se sobrar tempo depois das métricas, o caminho é um classificador leve (árvore ou regressão logística) sobre as mesmas cinco features, que continua inspecionável. Código em `visao/app/regras.py`.

## 2. Modelos pré-treinados: YOLOv8n e MediaPipe Pose

**RFC 5.5**: "modelos pré-treinados com ajuste fino, em vez de treinamento do zero".

O `n` (nano) é proposital: roda em CPU a taxa útil e o problema é achar uma pessoa inteira em cena, não distinguir raças de cachorro. O MediaPipe trabalha sobre o recorte de **uma** pessoa; é o YOLO com ByteTrack que resolve várias pessoas em cena e mantém a identidade entre quadros, sem a qual não existe análise temporal, só detecção de "pessoa deitada". Código em `visao/app/deteccao.py` e `visao/app/pose.py`.

## 3. Features invariantes a escala, aprendendo a altura de pé em execução

**RN10**: alteração brusca de postura, perda de verticalidade, permanência anormal no chão.

Nenhuma medida em pixel serve de limiar fixo, então toda feature é adimensional ou normalizada pelo corpo da própria pessoa. A altura de pé não dá para saber a priori: é aprendida pelo percentil 90 das alturas vistas (não o máximo, refém de um quadro esticado por ruído), e o classificador só começa depois de 8 quadros, porque antes disso "a razão de altura mente, e mentir cedo é pior do que calar". Código em `visao/app/caracteristicas.py`.

## 4. Declarar quando não consegue classificar

Não há requisito que peça isto; é a decisão mais importante do serviço. Se a pose não mostra ombros e quadris, o sistema expõe o motivo (`impedimento`) em vez de responder "normal". Um monitor que falha calado é pior que um que não existe, e um clipe não avaliável fica fora da matriz de confusão em vez de virar verdadeiro negativo. Código em `visao/app/pipeline.py` e `visao/app/avaliacao.py`.

## 5. A ocorrência nasce ao permanecer, não ao cair

**RN10** ("permanência anormal no chão") e **RN11**.

Entrar no estado CAIDO não gera ocorrência; permanecer 3 s gera. É a diferença entre "deitou" e "caiu e não levantou". O instante gravado é o em que a pessoa chegou ao chão, e ele entra na chave de deduplicação: reenviar o mesmo tombo não cria dois alertas. Código em `visao/app/regras.py` e `visao/app/publicador.py`.

## 6. Ocorrência e alerta na mesma transação; deduplicação por chave

**RF13, RF14, RF15, RNF16.**

Meio caminho seria o pior estado possível: um evento gravado que nunca notifica ninguém. A chave do evento (câmera, pessoa rastreada, instante) é chave primária de `stub_evento_publicado`; reenviar devolve o id antigo. O envio para o WebSocket acontece fora da transação, para nunca anunciar o que um rollback ainda poderia desfazer. Código em `backend/app/rotas/ocorrencias.py`.

## 7. WebSocket para o alerta, com polling lento como rede de segurança

**RNF07, RNF08**: alerta em até 5 s, sem recarregar a página.

Polling a cada 15 s não cumpre 5 s; a cada 1 s desperdiça banco. WebSocket resolve os dois; o polling de 20 s fica porque conexão de clínica cai e proxy derruba socket ocioso, e um alerta perdido nesse intervalo é um paciente no chão sem atendimento. Medido em 250 ms do registro ao painel. Código em `backend/app/alertas.py` e `frontend/src/app/data/useAlertas.ts`.

## 8. "Conectada" é derivada do último ping, não escrita

**RF30, RN15, RNF17.**

Coluna de status precisa de alguém para escrevê-la quando o dispositivo cai, e câmera que cai não avisa. Derivar de `ultimo_ping` nos últimos 90 s torna o dado verdadeiro por construção. O complemento veio depois: o serviço só pinga enquanto há quadro capturado, senão um processo vivo com a câmera morta manteria "conectada" no painel, a mentira silenciosa. Código em `backend/app/rotas/cameras.py` e `visao/app/publicador.py`.

## 9. A thread do pipeline não morre

**RNF16, RNF17.**

Backoff exponencial de 1 s a 60 s: insistir a cada segundo contra uma câmera que reinicia só atrasa o reboot dela; esperar um minuto fixo deixa o monitoramento cego por um minuto a mais que o necessário. O estado (`reconectando`, tentativa, próxima espera, erro cru) é exposto, não só logado, e o painel distingue serviço fora do ar de câmera fora do ar, porque os dois pedem ações diferentes. Código em `visao/app/servidor.py`.

## 10. RBAC no servidor, tenant no token, 404 em vez de 403

**RNF01, RNF02, RN01, RN02.**

Controle de acesso no cliente não é controle, é sugestão: quem chama a API direto ignora a interface inteira. A permissão é lida do perfil no banco a cada chamada; o tenant vem do token, nunca do parâmetro; recurso de outra clínica devolve 404, porque confirmar que ela existe já é informação. Código em `backend/app/seguranca.py`.

## 11. O serviço de visão autentica como um usuário

Reaproveitar o login humano custa menos código e abre menos superfície do que um token estático de máquina sem prazo de validade. A conta tem perfil SYSTEM com o mínimo: ler o cadastro da própria câmera e registrar ocorrência. Código em `visao/app/publicador.py` e `db/scripts/criar-servico-visao.sql`.

## 12. Regras de negócio como constraint

**RFC 2.5 e 5.2.**

A API pode ser reescrita; o esquema é o que sobrevive. O 1:1 entre ocorrência e alerta é um UNIQUE, os cinco status da RN11 são um CHECK, o log de acesso tem exatamente um ator. Código em `db/init/01_schema.sql`.

## 13. Clipe de 10 s, não fluxo contínuo; expurgo em dois lugares

**RNF05, RN08, RN09, RNF18.**

Gravar só 5 s antes e 5 s depois de cada ocorrência é a evidência mínima que o Demo Day e a auditoria precisam, sem armazenar rotina de pessoas. O expurgo roda na visão e na API para a retenção valer mesmo com um dos dois fora do ar, e a retenção acima de 24 h é recusada na subida, com uma exceção: em modo de teste o teto é 30 dias (item 20). O clipe só sai por rota autenticada da clínica dona. Código em `visao/app/clipes.py` e `backend/app/clipes.py`.

## 14. Nenhum número inventado na interface

A direction reprova "resultados aleatórios ou não replicáveis". O produto tinha um assistente de IA com previsões sorteadas, um chatbot que era dicionário de strings e um card "Precisão da IA 94,2%" sem medição. Tudo saiu; o card virou "Detecção de Quedas, precisão e recall ainda não medidos", até o arnês produzir número. Ver [[Validação do modelo|Validacao-do-modelo]].

## 15. Vídeos encenados, fora do Git

**RFC 5.5**, justificativa de LGPD.

Imagens reais de pacientes idosos são inviáveis no escopo acadêmico. Os clipes encenados vão cobrir os cenários-alvo (ainda não foram gravados; ver [[Validação do modelo|Validacao-do-modelo]]); só as anotações são versionadas, porque imagem de pessoa não entra em repositório. Limitação reconhecida: dados encenados não capturam toda a variabilidade de quedas reais.

## 16. Análise estática, CI e observabilidade sem serviço externo

**RFC 5.6**, núcleo comum da disciplina.

GitHub Actions roda typecheck, testes dos dois lados, build e, no job `seguranca`, Semgrep (segurança em Python e TypeScript, segredos), Bandit (Python) e as auditorias de dependência (`pip-audit`, `npm audit`) a cada push, com os relatórios como artefato. A direction cita SonarQube, SonarCloud e CodeClimate como exemplos; o requisito é "análise estática de código e segurança", e ferramentas que rodam dentro do CI o cumprem sem conta, sem token e sem depender da visibilidade do repositório. A observabilidade é um endpoint honesto por serviço mais uma tela, sem Prometheus ou Grafana: para um MVP acadêmico, infraestrutura que ninguém sobe no dia da apresentação é pior que ausência. Ver [[Observabilidade]].

Dois acréscimos depois, ambos no `docker-compose.yml`. O **Dozzle** mostra o log e o consumo dos contêineres ao vivo, sobe junto com a API e o banco e só abre a porta em `127.0.0.1`, porque o log pode ter dado de paciente. O **SonarQube Community** roda por pedido do professor, à parte (perfil `qualidade`), com PostgreSQL próprio, já que o banco embutido (H2) é vedado pelas directions. Fica fora do CI porque o servidor é local (quando a decisão foi tomada, o SonarCloud gratuito também exigia repositório público, e o repositório era privado); a análise estática do pipeline continua sendo o job `seguranca`. O gate local passou na análise de 24/11/2026, no commit `abe8cc5` (ver [[Qualidade de código|Qualidade-de-codigo]]). A cobertura enviada ao Sonar é só a do frontend: os testes de Python são `unittest` e não geram relatório de cobertura.

## 17. Repositório público

O repositório foi privado durante parte do semestre, por decisão tratada com o orientador. Hoje é **público** (`I4H-Tecnology/Cuidaihospitalmonitoringinterface`), como pedem a seção 5.6 e o RNF20 da RFC, e a errata que a versão privada exigiria deixou de ser necessária. Consequências: nada que identifique pessoa entra no Git (vídeos, clipes, manifesto dos registros de ensaio e ids reais ficam fora; os testes usam valores fictícios), e o repositório ainda não declara licença, o que importa porque o `ultralytics` é AGPL-3.0.

## 18. Prontuário além do MVP: evolução, linha do tempo, alergias, riscos e prescrições

**RFC 2.6** lista evolução clínica e linha do tempo clínica como fora do MVP. Em 13/09/2026, depois da entrega avaliada, o produto passou a tê-las, por decisão de produto (o sistema precisa ser usável e vendável, não só avaliado), junto com alergias e riscos. Duas tabelas novas, fora das 12 do DER; nenhuma coluna de exemplo. Evolução é registro sem edição nem exclusão, como `atendimento` e `log_acesso`; alergia e risco se inativam, como o acompanhante. A RFC entregue precede a decisão e fica sujeita a errata; este registro é a fonte até lá. Código em `backend/app/rotas/evolucoes.py`, `backend/app/rotas/riscos.py` e nas abas do PEP.

Na mesma data, a admissão passou a receber o quadro clínico inteiro: histórico médico e médico responsável no `paciente`, alergias em `risco_paciente` e o que o médico receitou em `prescricao` (15ª tabela; `backend/app/rotas/prescricoes.py`). O prescritor é texto, não chave para `usuario`, porque quem receita pode não ter conta na clínica. Prescrição se suspende, nunca se edita. Para o administrador admitir com tudo isso, o perfil ADMIN ganhou `clinical_logs:create`. Tudo é editável de dentro do prontuário pelo mesmo modal da admissão.

## 19. Módulo financeiro portável, embutido no MedSignal

**RFC 2.6** lista o financeiro como fora do MVP, e a limpeza de 13/09/2026 tirou a tela antiga de Financeiro porque era fachada: número inventado, nenhuma consulta. Em 26/09/2026 o financeiro voltou por decisão de produto, agora **com dado real** e como um **módulo à parte**, reaproveitável em outras empresas e projetos. Como no item 18, a RFC entregue precede a decisão e fica sujeita a errata.

Três decisões:

- **Portável por construção.** O pacote (`backend/financeiro`) e a interface (`frontend/src/modulos/financeiro`) não importam nada do MedSignal — há teste dos dois lados para isso. O contrato com quem hospeda é pequeno: um pool do Postgres e uma função que diz quem está chamando (o `Operador`). No MedSignal, esse contrato é `backend/app/integracao_financeiro.py`. Para um sistema que não é Python, o mesmo pacote sobe como serviço próprio e aceita um JWT assinado pelo sistema de origem (`servidor.py`).
- **As regras que importam ficam no banco.** Isolamento entre empresas por chave estrangeira composta, somas do título conferidas no COMMIT, período fechado por gatilho e auditoria por gatilho. É o mesmo princípio do item 12: a aplicação passa, o esquema fica.
- **A folha calcula e aceita ajuste.** O módulo calcula INSS, IRRF (com a redução da Lei 15.270/2025) e FGTS pelas tabelas oficiais de 2026, guardadas como dado com a norma de origem, mas o valor da contabilidade prevalece quando diverge, e a diferença fica registrada. Férias, 13º e rescisão ficaram fora desta versão.

Permissões em três módulos do RBAC: `finance` (dia a dia), `payroll` (folha: salário é dado pessoal e não deve ser visível a quem só lança conta a pagar) e `finance_admin` (capital e configurações). Código em `backend/financeiro` e `frontend/src/modulos/financeiro`; guia de uso em `backend/financeiro/README.md`.

## 20. Modo de teste: o que ele libera e como aparece

**RNF05, RN08, RN09** (retenção) e a demonstração do TCC.

`MEDSIGNAL_MODO_TESTE=true` vale para a API e a visão e muda três coisas, todas para a demonstração: a webcam passa a ser aceita como fonte (em operação só câmera IP), os clipes podem ficar até 30 dias (fora dele, o teto é 24 h e a configuração acima disso é recusada), e os registros de ensaio podem ser importados (item 21). Como isso se afasta da RFC, tem de ser visível: o painel mostra a faixa "MODO DE TESTE" em todas as telas, inclusive antes do login, perguntando o modo à API (`GET /api/modo-de-teste`) em vez de confiar numa variável gravada no build, que poderia divergir do servidor. Se a pergunta falhar, a faixa não aparece. Código em `backend/app/clipes.py`, `visao/app/config.py` e `frontend/src/app/components/TarjaModoTeste.tsx`.

**Mudança em 26/11/2026, por decisão do autor:** a faixa passou a ser desenhada só no ambiente de desenvolvimento (`import.meta.env.DEV`, em `frontend/src/app/App.tsx`; commit `0b26219`). No site publicado ela não aparece, embora a API e a visão de lá continuem em modo de teste (`/api/modo-de-teste` devolve `true`). Assim, o que o modo libera em produção não fica mais marcado na tela; a marcação continua no `localhost`.

## 21. Registros de ensaio controlado na demonstração

Em produção não há câmera de paciente. Para a banca ver em Alertas Clínicos o que o detector registrou, as ocorrências geradas pelo autor em testes com a webcam e os clipes de 10 s são levados à VPS **fora do Git** e importados por `backend/app/registros_de_ensaio.py`. O importador só roda em modo de teste, valida tudo antes de abrir o banco (manifesto, tamanho, SHA-256 e formato de cada clipe), grava tudo numa transação e não duplica. Cada registro aparece com o selo ENSAIO CONTROLADO, sem paciente, já encerrado, e fica **fora de todas as contagens** (`backend/app/ensaio.py`): uma ciência pré-marcada distorceria o tempo de resposta e os indicadores. Grava direto no banco, e não pela API, para não anunciar pelo WebSocket um alerta que não aconteceu agora.

## 22. Publicação pelo pipeline, com SSH como transporte

**RFC 5.6** e o núcleo comum (CI/CD). O Playbook veta deploy manual por SSH/FTP. Aqui quem publica é o job `publicar`, só em push na `main`, só depois dos cinco jobs verdes, e só a árvore do commit testado; o SSH é o meio de transporte, com a impressão digital do servidor conferida antes. Se a versão nova não ficar saudável, as imagens voltam sozinhas. A primeira publicação automática rodou em 26/11/2026 (execução #31, commit `d9aaeda`) e a segunda no mesmo dia (execução #36, commit `9731d8a`); antes disso a VPS tinha sido publicada à mão, em 24/11. Detalhes em [[Implantação e CI/CD|Implantacao-e-CI-CD]].

## 23. Retirada da tela App Paciente (26/11/2026)

Por decisão tomada com o orientador, saiu do projeto a tela da equipe que listava os acessos da família de toda a clínica (menu Sistema → App Paciente), junto com a rota que só ela usava (`GET /api/acompanhantes`, a lista da clínica). O resto do acesso do acompanhante (RF25 a RF28) **continua**: criar e revogar na aba Acompanhantes do prontuário, revogação automática na alta e o portal `/familia`. Como era a única tela da banca que usava o módulo `companions`, ele saiu do VISITOR e do TCC no seed de perfis (`db/init/02_perfis.sql`); bancos existentes não mudam. Nenhuma tabela, coluna ou registro foi removido. Consequência a declarar: os perfis da banca não têm mais tela que mostre RF25 a RF28; para demonstrar, é preciso um perfil que abra o prontuário.
