# Como rodar

Referência: RFC seção 5.6 (instruções de execução no README). Esta página é o resumo para rodar **localmente**; os detalhes por serviço estão em `README.md`, `backend/README.md`, `visao/README.md` e `visao/dados/README.md`. Produção (VPS) está em [[Implantação e CI/CD|Implantacao-e-CI-CD]] e `deploy/LEIA-ME.md`.

## Pré-requisitos

Docker Desktop (banco e API) e Node 22+ nativo no Windows (frontend). Para o serviço de visão com webcam, Python 3.12 nativo no Windows (contêiner não enxerga webcam).

## Subir a stack

```bash
cp .env.example .env          # preencha POSTGRES_PASSWORD e SECRET_KEY
cd frontend && npm install    # só na primeira vez
npm run dev:completo          # banco + API no Docker, depois o Vite
```

Sobe banco e API no Docker, espera os dois ficarem saudáveis e abre o frontend.
`Ctrl+C` derruba só o frontend; `docker compose down` desliga banco e API.
Separado: `docker compose run --rm dev` (banco e API, com aviso de pronto) e,
em outro terminal, `npm run dev` em `frontend/`.

O frontend roda fora do Docker de propósito: no Windows, lendo o código pela
pasta montada, cada arquivo levava de 10 a 21 s para abrir na primeira vez,
contra 0,1 s nativo (medido em 25/10/2026). O serviço `frontend-dev` continua
no compose, fora da subida padrão, para Linux ou projeto dentro do WSL2:
`docker compose --profile frontend-docker up -d frontend-dev`.

| Serviço | Endereço | O que é |
|---|---|---|
| frontend (`npm run dev`) | http://localhost:5173 | Vite com hot reload, nativo; lê o `.env` da raiz |
| `backend` | http://localhost:8000 | API; documentação interativa em `/docs`; liveness em `/health` |
| `db` | localhost:5432 | PostgreSQL 16, esquema criado na primeira subida |
| `adminer` | http://localhost:8081 | cliente web do banco, à parte: `docker compose up -d adminer` |
| `dozzle` | http://localhost:8888 | logs dos contêineres ao vivo, só em `127.0.0.1` |
| `sonarqube` | http://localhost:9000 | análise estática local, à parte (ver [[Qualidade de código|Qualidade-de-codigo]]) |

Gerar a chave de assinatura dos tokens:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

O backend em Docker é imagem, não bind mount: mudança em `backend/app` exige `docker compose up -d --build backend`.

## Primeiro acesso

O seed não cria usuários. Crie o administrador com `db/scripts/criar-admin.sql` e, para o serviço de visão registrar ocorrências, a conta de máquina com `db/scripts/criar-servico-visao.sql` (o script imprime o id da câmera para o `.env`). A conta da banca vem de `db/scripts/criar-usuario-tcc.sql` (perfil VISITOR, só leitura); o perfil TCC, que opera, se atribui pela tela Usuários. `db/scripts/demo-apresentacao.sql` cria pacientes de demonstração. Recriar o banco do zero: `docker compose down -v && docker compose up -d`.

## Serviço de visão

```bash
python -m venv visao/.venv
visao/.venv/Scripts/python.exe -m pip install --index-url https://download.pytorch.org/whl/cpu torch==2.5.1 torchvision==0.20.1
visao/.venv/Scripts/python.exe -m pip install -r visao/requirements.txt
visao/.venv/Scripts/python.exe visao/verificar_camera.py --listar     # quais webcams respondem
visao/.venv/Scripts/python.exe visao/servir.py                        # sobe em :8001 (ou na VISAO_PORTA do .env)
```

**A webcam só é aceita com `MEDSIGNAL_MODO_TESTE=true`**, e acende a luz física da câmera. Em operação a fonte é a câmera IP (`VISAO_FONTE=rtsp`). Para ensaiar sem câmera, `VISAO_FONTE=arquivo` com `VISAO_ARQUIVO` apontando para um vídeo: em tempo real ele se comporta como câmera e recomeça em laço ao terminar.

**Demonstração ao vivo num notebook:** deixe-o **na tomada**; na bateria a placa de vídeo fica no modo de economia e a visão cai para ~1 quadro por segundo (ver [[Observabilidade]]). Enquadre o corpo inteiro, em pé e deitado, num cômodo largo, com a queda atravessando a imagem; comece cada tentativa parado em pé 2 a 3 s (a altura de pé é aprendida em execução), fique no chão 4 a 5 s (a ocorrência exige 3 s, RN10) e fique em pé uns 2 s antes da próxima (a regra só rearma depois de 10 quadros em pé).

O modo de teste vale para o projeto inteiro: no ambiente de desenvolvimento (`npm run dev`) a interface exibe a faixa "MODO DE TESTE" em todas as telas (inclusive antes do login); no build de produção a faixa não é desenhada (desde 26/11/2026, ver [[Decisões técnicas|Decisoes-tecnicas]], item 20). A faixa lê o modo da API em `GET /api/modo-de-teste`; se a API não responder, a faixa não aparece. Em modo de teste os clipes podem ficar até 30 dias (fora dele, 24 h). Desligar o modo faz a visão recusar a webcam.

## Variáveis do `.env` que importam

| Variável | Para quê |
|---|---|
| `POSTGRES_PASSWORD`, `SECRET_KEY` | sem padrão, de propósito |
| `MEDSIGNAL_MODO_TESTE` | liga o modo de teste em todos os serviços |
| `VISAO_FONTE`, `VISAO_ARQUIVO`, `VISAO_RTSP_URL`, `VISAO_WEBCAM_INDICE` | de onde os quadros vêm |
| `VISAO_CAMERA_ID`, `VISAO_API_LOGIN`, `VISAO_API_SENHA` | câmera cadastrada que o processo observa e a conta de serviço; vazio = detecta sem registrar |
| `VISAO_CLIPES`, `VISAO_CLIPES_RETENCAO_HORAS`, `CLIPES_RETENCAO_HORAS` | clipe de evidência, na visão e na API: padrão 24 h; acima disso só em modo de teste, até 720 h (30 dias) |
| `VISAO_PORTA` | porta do serviço de visão (padrão 8001) |
| `LOG_LEVEL`, `LOG_FORMATO` | log dos dois serviços, `json` ou `texto` |
| `VITE_API_URL`, `VITE_VISAO_URL` | endereços que o navegador usa |

## Verificação

Na raiz do repositório (o Python do sistema não tem as dependências; use o da `visao/.venv`):

```bash
cd frontend && npm run typecheck && npm run test && cd ..
visao/.venv/Scripts/python.exe -m unittest discover -s backend/testes -t backend
visao/.venv/Scripts/python.exe -m unittest discover -s visao/testes -t .
python -m py_compile backend/app/*.py backend/app/rotas/*.py visao/app/*.py
```

Esperado em 26/11/2026 (commit `9731d8a`): tipos sem erro, **536** testes no frontend (6 ignorados), **153** no backend (1 pulado), **58** na visão (unittest, não pytest), tudo compilando. `npm run test:coverage` reescreve os pisos de cobertura em `frontend/vite.config.ts` quando a cobertura sobe; não commite essa mudança sem querer. O CI roda a mesma bateria e mais o módulo financeiro e a análise de segurança: ver [[Implantação e CI/CD|Implantacao-e-CI-CD]].

## Validar o detector

Protocolo e comandos em `visao/dados/README.md` e em [[Validação do modelo|Validacao-do-modelo]]. O UR Fall já foi avaliado (`visao/preparar_urfall.py`); as gravações próprias ainda não existem.
