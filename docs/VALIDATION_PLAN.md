# Plano de Validação — Liquidity Sweep Detector

**Versão:** 0.1.0  
**Estado:** plano preliminar

## 1. Objetivo

Verificar se as classificações LSD são reproduzíveis, não antecipam informação futura e acrescentam informação mensurável em relação a baselines simples.

## 2. Unidade de análise

Um evento candidato de violação de uma referência previamente identificada. Cada evento recebe timestamp de início, nível, direção e janela de observação.

Evitar contar múltiplas violações do mesmo nível como eventos independentes sem regra de agrupamento.

## 3. Baselines

Comparar, no mínimo:
- rompimento simples de máxima/mínima;
- rompimento com reclaim;
- reclaim + resposta de volume;
- reclaim + evidência de delta/absorção, quando disponível;
- modelo combinado com contexto VWAP.

A contribuição de cada variável deve ser avaliada por ablação.

## 4. Métricas

- precisão e recall das classes, quando houver rótulos independentes;
- retorno futuro por horizontes predefinidos;
- excursão favorável máxima (MFE) e adversa máxima (MAE);
- tempo até confirmação/invalidação;
- taxa de expiração;
- distribuição por horário e regime;
- sensibilidade a custos, spread e slippage;
- estabilidade entre períodos e contratos.

Não usar win rate isolado como evidência de qualidade.

## 5. Desenho experimental

1. Definir regras e parâmetros antes de examinar os resultados finais.
2. Construir conjunto de desenvolvimento e conjunto de teste temporalmente separado.
3. Aplicar validação walk-forward.
4. Impedir que eventos sobrepostos contaminem treino e teste.
5. Incorporar custos e latência plausíveis.
6. Reportar intervalos de confiança e tamanho da amostra.
7. Fazer análise por sessão, horário, volatilidade e dias de evento macro.
8. Registrar resultados negativos e alterações de hipótese.

## 6. Controles contra vieses

- Nenhum pivô pode ser usado antes de estar confirmado em tempo real.
- Máxima/mínima do dia só pode ser considerada conhecida até o timestamp corrente.
- Normalizações devem usar apenas dados passados.
- Parâmetros não podem ser otimizados no conjunto final de teste.
- Ajustes sucessivos devem ser contabilizados como múltiplas tentativas.
- Resultados devem ser comparados com baseline de entrada aleatória ou simples, quando aplicável.

## 7. Critérios para avançar

A implementação operacional só deve avançar quando:
- fontes de dados estiverem identificadas e auditadas;
- definições dos eventos forem determinísticas;
- testes unitários cobrirem estados e casos extremos;
- backtest temporal não apresentar look-ahead;
- resultados líquidos de custos forem estáveis em períodos fora da amostra;
- limitações e degradações por ausência de dados estiverem documentadas.

Não há limiar de rentabilidade aprovado nesta fase.
