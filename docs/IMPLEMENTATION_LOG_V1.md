# Registro de Implementação — LSD V1

**Data:** 2026-12-06  
**Alvo:** Profit One 5.0.4.43 (licença Cliente)  
**Branch:** main  
**Marco:** M0 — Smoke tests de compatibilidade NTSL  
**Estado:** quatro smoke tests compilados pelo usuário; validação comparativa dos valores ainda pendente

## 1. Objetivo do marco

Validar de forma isolada as séries e funções que poderão compor o núcleo LSD-CORE-ONE, evitando integração prematura de dependências incompatíveis com o Profit One.

## 2. Fontes criadas

- `src/ntsl/tests/LSD_P1_001_OHLC.src`
- `src/ntsl/tests/LSD_P1_002_VOLUME.src`
- `src/ntsl/tests/LSD_P1_003_TRADES.src`
- `src/ntsl/tests/LSD_P1_004_FINANCIALVOL.src`
- `src/ntsl/tests/LSD_P1_005_VWAP_DAILY.src`

Os scripts são indicadores passivos, sem envio de ordens, sem PRINT e sem ConsoleLog.

## 3. Base documental

Os protótipos foram escritos a partir do Manual NTSL 4.4 fornecido no projeto:
- Estrutura de indicador e instrução Plot: capítulo 2 e exemplos introdutórios.
- Séries OHLC e Volume: seção 4.2.
- FinancialVol(Boolean, Boolean): seção 20.53, página impressa 306.
- Trades(): seção 20.147, página impressa 431.
- VWAP(Periodo): seção 20.151, página impressa 435; período 1 = diário.
- Date() e Time(): capítulo 16; usar o horário do candle para lógica histórica, não o relógio do sistema.

## 4. Estado de validação

### P1-001 — OHLC

- **Compilação:** PASS — usuário confirmou que `LSD_P1_001_OHLC.src` compilou no Profit One 5.0.4.43.
- **Ambiente observado:** Profit One 5.0.4.43; gráfico WINFUT WINZ26 60000T, conforme captura enviada.
- **Execução/plots:** PENDENTE — a captura mostra o gráfico após a compilação, mas não permite confirmar isoladamente que os quatro plots Open, High, Low e Close estão visíveis e coincidentes com os candles.
- **Evidência:** captura de tela enviada pelo usuário em 2026-12-06; não foi exibida mensagem de erro do compilador.
- **Conclusão:** primeira dependência OHLC aceita pelo compilador nesse ambiente. Ainda não equivale à validação de todos os valores em execução.

### P1-002 — Volume

- **Compilação:** PASS — usuário confirmou que `LSD_P1_002_VOLUME.src` compilou no Profit One 5.0.4.43.
- **Execução/plot:** PASS parcial — a captura mostra o indicador LSD com uma série plotada e escala numérica, consistente com a execução do indicador.
- **Validação numérica:** PENDENTE — ainda não foi comparado candle a candle com a série de volume nativa do Profit.
- **Evidência:** captura de tela enviada pelo usuário em 2026-12-06.
- **Conclusão:** o acesso à série Volume compila e produz saída visual; a equivalência numérica com a referência nativa ainda precisa ser confirmada.

### P1-003 — Trades()

- **Compilação:** PASS — usuário confirmou que `LSD_P1_003_TRADES.src` compilou no Profit One 5.0.4.43.
- **Execução/plot:** PASS parcial — a captura mostra uma série numérica plotada, com valores próximos de 60 mil em diversos segmentos e redução nos trechos finais/parciais.
- **Contexto do gráfico:** WINFUT em gráfico de 60000T. Como o gráfico é baseado em contagem de negócios, os valores observados próximos de 60 mil são coerentes com esse contexto, mas não constituem validação independente da função.
- **Validação numérica:** PENDENTE — comparar Trades() barra a barra com a ferramenta Negócios ou fonte nativa equivalente, confirmando unidade e tratamento de barras incompletas.
- **Evidência:** captura de tela enviada pelo usuário em 2026-12-06.
- **Conclusão:** a função compila e produz saída visual no ambiente-alvo; equivalência numérica ainda não certificada.

### P1-004 — FinancialVol(False, False)

- **Compilação:** PASS — usuário confirmou que `LSD_P1_004_FINANCIALVOL.src` compilou no Profit One 5.0.4.43.
- **Execução/plot:** PASS parcial — a captura mostra uma série numérica plotada e escala abreviada em bilhões.
- **Validação numérica:** PENDENTE — comparar barra a barra com o Volume Financeiro nativo, confirmando unidade, moeda, inclusão de contratos e tratamento de barras incompletas.
- **Evidência:** captura de tela enviada pelo usuário em 2026-12-06.
- **Conclusão:** a chamada FinancialVol(False, False) compila e produz saída visual no ambiente-alvo. Não considerar a unidade ou a equivalência econômica validadas apenas pela escala do gráfico.

### Demais smoke tests

VWAP(1) permanece PENDENTE de compilação e execução.

## 5. Próximo marco

Após concluir as comparações numéricas de OHLC/Volume e receber os resultados dos três smoke tests restantes:
1. corrigir apenas incompatibilidades comprovadas;
2. validar reset diário às 09:00 BRT usando Date()/Time() do candle;
3. implementar a máquina de estados do sweep/reclaim/acceptance;
4. integrar VWAP e métricas auxiliares somente após validar seu escopo de sessão.
