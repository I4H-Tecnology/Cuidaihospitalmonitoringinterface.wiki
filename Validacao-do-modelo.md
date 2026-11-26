# Validação do modelo

Referência: RFC seção 1.6 (Métricas de Sucesso) e 5.5 (Métricas de avaliação do modelo, etapa 6 do pipeline).

## Estado em 26/11/2026: a meta da RFC não foi medida

**Não existe número de recall, precisão, F1 ou latência medido na base que a RFC define** (gravações próprias encenadas): essas gravações ainda não foram feitas. O único número medido é o de um conjunto público externo, o **UR Fall**, e ele **não é o número da RFC**. Qualquer outro valor que apareça no projeto para essas métricas está errado e deve ser corrigido.

Nesta linha de projeto isso é dito com todas as letras, não escondido: um número inventado de IA reprova, e um número ruim explicado vale mais que nenhum.

## O que foi medido: UR Fall (16/11/2026)

Kwolek e Kępski (2014), UR Fall Detection Dataset, câmera 0: 70 clipes, 30 quedas e 40 atividades normais. Licença CC BY-NC-SA 4.0 (uso acadêmico, não comercial). Resultados versionados em `visao/dados/resultados/ur-fall/` (com `LEIA-ME.md`), medidos em **16/11/2026 no commit `f64c1b2`**. Não houve avaliação nova depois disso: o CI verde roda os testes, não reavalia o detector. De `f64c1b2` até `a44400c`, `visao/app` mudou só em `config.py` (retenção dos clipes), `fonte_video.py` (ritmo do arquivo no modo tempo real) e `clipes.py` (gravação pelo ffmpeg); detecção, pose, features, regras e o arnês de avaliação não mudaram (conferido no histórico do Git). Por isso o resultado é tratado como válido para a lógica de detecção atual, mas não foi medido de novo.

| Medição | Recall | Precisão | FP (atividades normais) | Não avaliáveis |
|---|---:|---:|---:|---:|
| Referência, 70 clipes como são, limiares padrão | 0% (0 de 16 avaliáveis) | não medido | 0 de 39 | 15 |
| Calibração, melhor de 729 combinações (35 clipes) | 6,7% (1 de 15) | 100% | 0 de 20 | 0 |
| **Teste, limiares calibrados** | **0% (0 de 15)** | não medido | 0 de 19 | 1 |
| **Teste, limiares padrão** | **0% (0 de 15)** | não medido | 0 de 19 | 1 |

**Extensão sintética.** Os clipes são curtos demais para a RN10 (a pessoa fica no chão de 0,2 a 2,1 s até o fim, e a ocorrência exige 3 s) e para o detector aprender a altura de pé (8 quadros). Por isso as medições "estendidas" repetem o primeiro quadro por 2 s e, nas quedas, o último por 4 s. É dado sintético e está declarado assim.

**Por que falhou.** Depois que a pessoa chega ao chão, só há pessoa detectada em 32% dos quadros; nas quedas em que há pose, ângulo do tronco e razão de aspecto indicam "deitado", mas a razão de altura fica perto de 1,0, porque a referência de pé aprendida não se separa da deitada. Causas prováveis: câmera baixa e paralela ao chão, pessoa cortada na base do quadro e resolução de 320×240. O MedSignal pede câmera lateral ou diagonal a 2–2,5 m com o corpo inteiro em quadro, o que o UR Fall não cumpre. **Isso explica o resultado, não o corrige:** a meta da RFC continua sem prova.

**Números que não valem para o código publicado.** Uma branch local de ajuste do rastreio (`continuidade-rastreio`) chegou a 4 e 5 de 30 quedas nessa mesma base estendida. Ela não está no GitHub nem no que roda; esses números não devem ser citados como do MedSignal.

## Os alvos (RFC 1.6)

| Métrica | Alvo | Por quê |
|---|---|---|
| Recall (sensibilidade) | ≥ 90% | deixar de detectar uma queda real é mais grave do que um alerta indevido |
| Precisão | ≥ 80% | alerta indevido custa a confiança da equipe |
| Taxa de falsos positivos | ≤ 15% | por período de monitoramento |
| Latência | ≤ 5 s | da detecção à emissão do alerta |

A RFC prioriza recall sobre precisão. Isso vira a regra de decisão da calibração: **maximizar recall, sujeito a precisão ≥ 0,80**, fixada no código antes de qualquer resultado ser olhado (`visao/calibrar.py`).

## Base de dados

Vídeos encenados próprios, por barreira ética e de LGPD para usar imagens reais de pacientes (RFC 5.5). Mínimo de 20 clipes de 10 a 20 s, metade com queda (queda da cama, ao caminhar, para trás, escorregão, permanência no chão, já no chão ao entrar em cena) e metade sem (sentar rápido, agachar, deitar e levantar, amarrar o sapato, alongar no chão, sair e voltar ao quadro). Câmera lateral ou diagonal, a 2 a 2,5 m, enquadrando o corpo inteiro em pé e deitado. Os vídeos **não entram no Git**; só as anotações. Protocolo completo em `visao/dados/README.md`.

Limitação reconhecida pela própria RFC: dados encenados não capturam toda a variabilidade de quedas reais.

**Ensaio ao vivo de 26/11/2026 (não é medição).** Com a webcam, o autor encenou quedas em dois lugares. Num corredor estreito, com a câmera baixa olhando reto e a queda na direção da câmera, não houve detecção: a cabeça saía do quadro e o corpo deitado continuava "alto" na imagem. Num cômodo largo, com a queda atravessando a imagem, o serviço marcou a pessoa como caída e publicou a ocorrência com o clipe. Não houve contagem de tentativas, então **nenhum número sai daí**; serve só como indício a favor da explicação do UR Fall (enquadramento) e como lição para as gravações: câmera alta, cômodo largo e quedas em mais de uma direção, inclusive a desfavorável, para o resultado não ficar inflado. **As gravações da base ainda não foram feitas.**

**Ética e dados.** A direction da linha IA não aceita dataset pronto como dado da solução, nem base sem autorização. O UR Fall entra só como teste de generalização, com a licença registrada. As gravações próprias, quando forem feitas, serão de pessoas que consentiram e ficarão fora do Git.

**Três fontes de vídeo diferentes, que não se confundem:**

| Fonte | Para quê | O que se sabe |
|---|---|---|
| UR Fall (câmera 0) | avaliação do detector (tabela acima) | conjunto público, licença CC BY-NC-SA 4.0, resultados versionados |
| Clipes de ensaio do autor | registros de ensaio na demonstração ([[Decisões técnicas|Decisoes-tecnicas]], item 21) | gravados pelo autor com a webcam, fora do Git; **não** são base de avaliação |
| Vídeo da VPS (`demo.mp4`) | alimentar a visão em produção, que não tem câmera | clipes de **atividades normais (ADL, sem queda) do UR Fall**, origem confirmada pelo autor em 26/11/2026; o arquivo em uso foi conferido em `/visao/estado` no mesmo dia. Por não ter queda, ele não gera ocorrência: mostra a visão funcionando, não um acerto do detector |

O vídeo da VPS vem do mesmo conjunto da avaliação, mas cumpre outro papel: é só a imagem que a demonstração exibe. A licença CC BY-NC-SA 4.0 pede atribuição (Kwolek e Kępski, 2014) e uso não comercial, e isso vale também para a exibição pública na VPS.

## Anotação

Um CSV, uma linha por clipe: `arquivo, tem_queda, inicio_s, fim_s, cenario, observacao` e, opcionalmente, `conjunto` para fixar a divisão à mão. `inicio_s` e `fim_s` marcam a janela em que o alerta seria correto.

## Metodologia

**Mesmo pipeline do ao vivo.** O arnês (`visao/avaliar.py`) roda o `PipelineDeteccao` real lendo o arquivo com timestamp em segundos de vídeo e amostragem por passo fixo de quadros, para o mesmo clipe produzir sempre o mesmo resultado. Um caminho separado só para avaliar mediria outra coisa.

**Holdout.** `visao/calibrar.py` divide os clipes em calibração e teste antes de qualquer varredura, estratificando por `tem_queda`, com semente registrada. A grade de limiares é varrida só no conjunto de calibração; o número que vai para a RFC sai de **uma** rodada no conjunto de teste. Calibrar e medir no mesmo conjunto produz um número bonito que não se sustenta.

**Matriz de confusão por clipe.**

| Veredito | Quando |
|---|---|
| TP | tinha queda e houve alerta entre `inicio_s` e `fim_s` + tolerância (5 s, o alvo de latência) |
| FN | tinha queda e nenhum alerta na janela |
| FP | não tinha queda e houve alerta |
| TN | não tinha queda e nenhum alerta |
| não avaliável | o pipeline classificou gente em menos de 8 quadros: **não entra na matriz** |

O último veredito existe porque um clipe em que a câmera não mostrou o corpo inteiro não é um acerto do sistema, e contá-lo como verdadeiro negativo inflaria a precisão.

**Seis métricas.** Acurácia, precisão, recall, F1, taxa de FP (= FP / (FP + TN)) e latência (média, p95 e máxima, do `inicio_s` anotado ao primeiro alerta). Denominador zero vira "não medido" no relatório, nunca 0% ou 100%. Como a ocorrência só nasce após 3 s de permanência no chão (RN10), a latência medida inclui esses 3 s por construção.

**Replicabilidade.** `metricas.json` registra a semente, o hash do peso do YOLO, as versões das bibliotecas e o commit. As features extraídas ficam em cache por clipe, de modo que a varredura de limiares reaplica só a camada de regras.

## O que já foi verificado do arnês

- 29 testes sem vídeo (`visao/testes/test_avaliacao.py`): leitura e validação das anotações, divisão holdout, casamento alerta versus janela, cálculo das métricas com "não medido", reprodução da camada de regras sobre trilhas sintéticas (queda gera uma ocorrência no instante certo; agachar e deitar-e-levantar não geram).
- Teste de fumaça de `avaliar.py` e `calibrar.py` sobre um clipe sintético sem corpo inteiro, que saiu como não avaliável por "quadris fora de vista", o comportamento esperado.
- Execução completa no UR Fall (acima), com holdout, semente 42 e `metricas.json` registrando peso do YOLO, versões e commit.

## Quando as gravações próprias existirem

```bash
visao/.venv/Scripts/python.exe visao/calibrar.py
visao/.venv/Scripts/python.exe visao/avaliar.py --conjunto teste --divisao <pasta>/divisao.csv --limiares <pasta>/limiares.json
```

O `metricas.md` dessa rodada é o que vai para a RFC, o pôster e o card "Detecção de Quedas" do dashboard, que hoje está sem número de propósito. Se o alvo não for atingido, publica-se assim mesmo, com a análise de `erros.csv`: um recall de 82% explicado vale mais que um número redondo sem explicação.
