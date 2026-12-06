# Registro de Implementação — LSD V1

**Data:** 2026-12-06  
**Alvo:** Profit One 5.0.4.43 (licença Cliente)  
**Branch:** main  
**Marco:** M0 — Smoke tests de compatibilidade NTSL  
**Estado:** fontes iniciais criadas; testes na plataforma pendentes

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

Nenhum dos scripts foi compilado ou executado no Profit One 5.0.4.43. Todos permanecem PENDENTES até que haja evidência do compilador e comparação no gráfico.

## 5. Próximo marco

Após receber os resultados dos cinco smoke tests:
1. corrigir apenas incompatibilidades comprovadas;
2. validar reset diário às 09:00 BRT usando Date()/Time() do candle;
3. implementar a máquina de estados do sweep/reclaim/acceptance;
4. integrar VWAP e métricas auxiliares somente após validar seu escopo de sessão.
