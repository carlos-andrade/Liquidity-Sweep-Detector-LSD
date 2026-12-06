# Plano de Validação — Liquidity Sweep Detector

**Versão:** 0.2.0  
**Estado:** plano preliminar  
**Plataforma mínima:** Profit One

## 1. Objetivo

Verificar que o núcleo compila e funciona no Profit One, que os eventos são reproduzíveis, não utilizam informação futura e acrescentam informação mensurável frente a baselines simples.

## 2. Portão de compatibilidade obrigatório

Antes de backtest ou qualquer módulo avançado:
1. Compilar núcleo usando apenas funções confirmadas no Profit One.
2. Executar no gráfico WINFUT intraday.
3. Testar replay e histórico.
4. Confirmar reinício dos estados na abertura de cada sessão.
5. Demonstrar que ausência de Delta, L1 ou recursos Ultra não impede o núcleo.
6. Arquivar build, licença, feed, scripts, mensagens do compilador e resultados.

Falha neste portão bloqueia o avanço para implementação funcional.

## 3. Unidade de análise

Evento de violação de referência criada e conhecida previamente no mesmo dia. Cada evento recebe timestamp, referência, direção, excursão, estado de reclaim/acceptance e janela de confirmação.

Eventos repetidos no mesmo nível devem seguir regra de agrupamento predefinida.

## 4. Baselines

Comparar:
- rompimento simples;
- rompimento com reclaim;
- reclaim + volume relativo intrassessão;
- reclaim + confirmação estrutural;
- contexto VWAP, se disponível no One;
- módulos Delta/OFI somente em experimentos separados de versões superiores.

A contribuição incremental deve ser medida por ablação.

## 5. Métricas

- precisão/recall quando houver rótulos independentes;
- retorno futuro por horizontes predefinidos;
- MFE e MAE;
- tempo até reclaim, confirmação, invalidação ou expiração;
- taxa de eventos ambíguos OHLC;
- taxa de expiração;
- resultados por horário e regime;
- custos, spread e slippage;
- estabilidade temporal.

Win rate isolado não comprova qualidade.

## 6. Desenho experimental

1. Definir regras e parâmetros antes de examinar o teste final.
2. Separar amostras cronologicamente.
3. Aplicar walk-forward.
4. Impedir contaminação por eventos sobrepostos.
5. Incorporar custos e latência plausíveis.
6. Reportar amostra e intervalos de confiança.
7. Segmentar por horário, volatilidade e calendário macro.
8. Registrar resultados negativos.

## 7. Controles de integridade

- Nenhum pivô antes da confirmação temporal.
- Máxima/mínima intraday conhecida apenas até o timestamp corrente.
- Baselines e médias usam apenas dados do dia atual e dados passados.
- Todos os acumuladores, médias, estados e janelas reiniciam na abertura da sessão.
- Não importar automaticamente níveis ou estatísticas do dia anterior.
- Barras OHLC com sequência intrabar desconhecida são marcadas como ambíguas.
- Nenhum parâmetro é otimizado no conjunto final de teste.

## 8. Critérios para avançar

- Compatibilidade Profit One comprovada.
- Definições determinísticas.
- Testes de estado e casos extremos.
- Ausência de look-ahead.
- Resultados fora da amostra e líquidos de custos.
- Degradação controlada para dados indisponíveis.
- Evidências reproduzíveis e versionadas.

Não existe limiar de rentabilidade aprovado nesta fase.
