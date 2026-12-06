# Ambiente de Referência — Profit One 5.0.4.43

**Projeto:** Liquidity Sweep Detector (LSD)  
**Registro:** ENV-PROFIT-ONE-001  
**Data do registro:** 2026-12-06  
**Branch:** main  
**Estado:** ambiente informado pelo usuário; testes técnicos pendentes

## 1. Identificação confirmada

| Campo | Valor |
|---|---|
| Plataforma | Profit One |
| Versão/build | 5.0.4.43 |
| Tipo de licença exibido | Cliente |
| Evidência | Captura de tela enviada pelo usuário nesta conversa |
| Data/hora exibida na captura | 02/12/2026 19:13 |

## 2. Consequência para o desenvolvimento

A versão 5.0.4.43 passa a ser o primeiro alvo concreto de compatibilidade do LSD-CORE-ONE. O núcleo será desenvolvido sem dependência de funções exclusivas do Profit Pro, Profit Ultra, módulo Scalper ou Automação Premium.

A confirmação da versão não comprova, por si só, a disponibilidade efetiva de cada função NTSL na licença, no feed ou no contexto de execução. A disponibilidade documental do Manual NTSL 4.4 deverá ser seguida de compilação e teste no ambiente identificado.

## 3. Próxima sequência técnica

1. Criar scripts mínimos independentes para OHLC, volume e funções auxiliares.
2. Compilar cada recurso isoladamente no Editor de Estratégias.
3. Registrar erros, mensagens e limitações do compilador.
4. Validar Trades(), FinancialVol(False, False) e VWAP(1) separadamente.
5. Validar o reset matemático dos dados do LSD às 09:00 BRT, sem incorporar pré-abertura.
6. Só então integrar as funções aprovadas no LSD-CORE-ONE.

## 4. Estado dos testes

| Verificação | Estado |
|---|---|
| Versão/build identificada | CONFIRMADO |
| Tipo de licença identificado | CONFIRMADO |
| Editor de Estratégias aberto | PENDENTE |
| Compilação de indicador mínimo | PENDENTE |
| Trades() | PENDENTE |
| FinancialVol(False, False) | PENDENTE |
| VWAP(1) e reset às 09:00 | PENDENTE |
| Execução em gráfico WINFUT | PENDENTE |

**Regra de evidência:** não marcar qualquer teste de compilação ou execução como aprovado sem resultado observado no Profit One 5.0.4.43.
