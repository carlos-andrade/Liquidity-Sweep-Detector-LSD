# Liquidity Sweep Detector (LSD)

**Projeto:** Liquidity Sweep Detector — LSD  
**Estado:** investigação, especificação e preparação do primeiro ciclo de compatibilidade  
**Versão documental:** 0.2.2  
**Data de atualização:** 2026-12-06
**Ambiente de referência confirmado:** Profit One 5.0.4.43 (licença Cliente; build informada pelo usuário)  
**Branch principal:** main

## Objetivo

Investigar, especificar e implementar um sistema intraday capaz de mapear referências de liquidez, detectar varreduras, avaliar a resposta do preço ao fluxo e classificar reversão, continuação ou ausência de confirmação.

O projeto não presume que toda violação de máxima/mínima seja manipulação. “Caça-stop” é expressão operacional informal; o sistema mede eventos observáveis e não atribui intenção a participantes.

## Requisito de plataforma obrigatório

A plataforma mínima suportada é Profit One. O LSD deverá funcionar no Profit One e manter compatibilidade progressiva com Profit Pro e Profit Ultra.

- Profit One: núcleo funcional obrigatório; ambiente de referência confirmado pelo usuário: versão 5.0.4.43, licença Cliente. Não depender de funções exclusivas de Pro/Ultra/Scalper.
- Profit Pro: pode habilitar módulos adicionais de agressão, se a licença e a versão disponibilizarem as funções.
- Profit Ultra: pode habilitar extensões adicionais, sem torná-las dependências do núcleo.

Toda função NTSL deverá ser classificada por disponibilidade e validada por compilação e execução em cada produto. Disponibilidade documental não equivale a teste concluído na instalação.

## Mercado e sessão

- Mercado inicial: WINFUT (B3).
- Ambiente: intraday / Day Trade.
- Abertura matemática V1: 09:00 BRT.
- Pré-abertura das 08:55 às 09:00 excluída dos acumuladores.
- Todos os acumuladores, médias, baselines, estados e referências automáticas reiniciam às 09:00.
- Nenhuma estatística ou nível automático do pregão anterior entra nos cálculos V1.

## Arquitetura aprovada

1. Liquidity Mapping: níveis de referência intraday conhecidos em tempo real.
2. Sweep Detection: violação mensurável sem exigir reversão.
3. Price/Volume Response: volume, negócios, volume financeiro e deslocamento do preço.
4. Order Flow Extensions: agressão e delta quando a versão permitir; opcionais no núcleo One.
5. VWAP Context: VWAP diária após validação de sessão.
6. Confirmation Engine: reclaim, aceitação, continuação, invalidação e expiração.
7. Evaluation: replay, backtest possível, custos, slippage e validação fora da amostra.

## Camadas de compatibilidade

| Camada | Plataforma mínima | Conteúdo |
|---|---|---|
| LSD-CORE | Profit One | OHLC, volume, Trades, FinancialVol, VWAP diária e estrutura |
| LSD-BOOK-L1 | Profit One, após teste | melhor bid/ask, quantidades e spread; OFI L1 somente se a amostragem temporal for confiável |
| LSD-DELTA | Profit Pro ou superior, conforme manual/licença | agressão compradora/vendedora e delta |
| LSD-ADVANCED | Profit Ultra/recursos adicionais | volume por preço e outras extensões efetivamente disponíveis |

A falta de Delta/OFI não pode impedir a detecção estrutural no Profit One. O sistema deverá declarar quais evidências estão disponíveis e não inventar proxies.

## Documentação

- docs/ARCHITECTURE.md
- docs/SPECIFICATION_V1.md
- docs/MATHEMATICAL_MODEL_V1.md
- docs/RESEARCH_NOTES.md
- docs/DATA_REQUIREMENTS.md
- docs/NTSL_COMPATIBILITY_AUDIT.md
- docs/PROFIT_ONE_TEST_MATRIX.md
- docs/VALIDATION_PLAN.md
- docs/GLOSSARY.md

## Regras de rigor

- Profit One é requisito de aceitação.
- Não depender de funções exclusivas do Pro/Ultra/Scalper no núcleo.
- Não inferir intenção/manipulação pelo gráfico.
- Não confundir volume, Trade Delta, Cumulative Delta e OFI.
- Não chamar snapshot L1 de OFI completo.
- Não usar VIX como gatilho isolado.
- Não misturar sessões: reinício diário às 09:00 BRT.
- Sem look-ahead, repainting ou otimização no conjunto final de teste.
- Registrar fontes, versão, limitações, parâmetros e resultados negativos.
- Não declarar rentabilidade sem validação reproduzível.

## Primeira implementação

Foi criado `src/ntsl/core/LSD_CORE_ONE_V1_0_0.src` (V1.0.0-ALPHA), primeiro núcleo NTSL integrado. Implementa detecção de novo dia por `Date <> Date[1]`, gate às 09:00 BRT via `TimeExchange()`, inicialização e atualização de máxima/mínima da sessão e marcação visual de novos extremos. O usuário confirmou a compilação no Profit One 5.0.4.43 e enviou captura com níveis intradiários plotados no WINFUT 60000T. A execução visual foi aprovada parcialmente; reset entre datas, gate antes das 09:00 e marcadores de novos extremos ainda exigem validação em replay. Não classifica extensões como sweeps confirmados e não calcula reclaim/acceptance.

## Nova versão em teste

Foi criada `src/ntsl/core/LSD_CORE_ONE_V1_1_0_SWEEP.src` (V1.1.0-ALPHA), com organização modular inspirada no padrão de engenharia do BRICKMASTER. Inclui detecção de sweep superior/inferior por excursão configurável, reclaim por fechamento e marcação de barra ambígua. **Ainda não compilada** no Profit One; não substituir a V1.0.0-ALPHA já compilada até a nova versão passar pelos testes.

## Estado atual

Governança, investigação, especificação, modelo matemático e primeira implementação alpha estão no repositório. Profit One 5.0.4.43 é o ambiente de referência. Os smoke tests isolados foram compilados pelo usuário; o núcleo integrado ainda não foi compilado nem testado.
