# Liquidity Sweep Detector (LSD)

**Projeto:** Liquidity Sweep Detector — LSD  
**Estado:** investigação e especificação inicial  
**Versão documental:** 0.2.1  
**Data de atualização:** 2026-12-06  
**Branch principal:** `main`

## Objetivo

Investigar, especificar e implementar um sistema intraday capaz de mapear referências de liquidez, detectar varreduras, avaliar a resposta do preço ao fluxo e classificar reversão, continuação ou ausência de confirmação.

O projeto não presume que toda violação de máxima/mínima seja manipulação. “Caça-stop” é expressão operacional informal; o sistema mede eventos observáveis e não atribui intenção a participantes.

## Requisito de plataforma obrigatório

**A plataforma mínima suportada é Profit One.** O LSD deverá funcionar no Profit One e manter compatibilidade progressiva com Profit Pro e Profit Ultra.

- Profit One: núcleo funcional obrigatório; não depender de funções exclusivas de Pro/Ultra/Scalper.
- Profit Pro: pode habilitar módulos adicionais de agressão, se a licença e a versão disponibilizarem as funções.
- Profit Ultra: pode habilitar extensões adicionais, sem torná-las dependências do núcleo.

Toda função NTSL deverá ser classificada por disponibilidade e validada por compilação e execução em cada produto. “Disponível no manual” não equivale a teste concluído na instalação.

## Mercado e ambiente prioritários

- Mercado inicial: WINFUT (B3).
- Ambiente: intraday / Day Trade.
- Plataforma-alvo: Profit One em diante.
- Linguagem: NTSL, respeitando o subconjunto compatível com Profit One.
- Abordagem: sistema combinado — sweep + evidências de resposta do fluxo + confirmação pós-evento.

## Arquitetura aprovada

1. **Liquidity Mapping:** níveis de referência conhecidos em tempo real.
2. **Sweep Detection:** violação mensurável sem exigir reversão.
3. **Price/Volume Response:** volume, negócios e deslocamento do preço.
4. **Order Flow Extensions:** agressão e delta quando a versão permitir; opcionais no núcleo One.
5. **VWAP Context:** contexto intraday, com reinício/sessão testados.
6. **Confirmation Engine:** reclaim, aceitação, continuação, invalidação e expiração.
7. **Evaluation:** replay, backtest possível, custos, slippage e validação fora da amostra.

## Camadas de compatibilidade

| Camada | Plataforma mínima | Conteúdo |
|---|---|---|
| LSD-CORE | Profit One | preço, OHLC, volume, negócios e regras estruturais |
| LSD-BOOK-L1 | Profit One, após teste | melhor bid/ask, quantidades e spread; OFI L1 somente se a amostragem temporal for confiável |
| LSD-DELTA | Profit Pro ou superior, conforme manual/licença | agressão compradora/vendedora e delta |
| LSD-ADVANCED | Profit Ultra/recursos adicionais | volume por preço e outras extensões efetivamente disponíveis |

A falta de Delta/OFI não pode impedir a detecção estrutural no Profit One. O sistema deverá declarar quais evidências estão disponíveis e não inventar proxies.

## Classificações

- `SWEEP_BULLISH_CANDIDATE`
- `SWEEP_BEARISH_CANDIDATE`
- `BREAKOUT_CONTINUATION`
- `REVERSAL_CONFIRMED_BULLISH`
- `REVERSAL_CONFIRMED_BEARISH`
- `NO_CONFIRMATION`
- `INVALIDATED`
- `EXPIRED`

São estados de pesquisa, não recomendações automáticas de compra/venda.

## Documentação

- `docs/ARCHITECTURE.md`: arquitetura técnica.
- `docs/SPECIFICATION_V1.md`: requisitos funcionais V1.
- `docs/MATHEMATICAL_MODEL_V1.md`: definições matemáticas iniciais.
- `docs/RESEARCH_NOTES.md`: investigação e referências.
- `docs/DATA_REQUIREMENTS.md`: dados e qualidade.
- `docs/NTSL_COMPATIBILITY_AUDIT.md`: compatibilidade por produto.
- `docs/PROFIT_ONE_TEST_MATRIX.md`: testes obrigatórios no Profit One.
- `docs/VALIDATION_PLAN.md`: protocolo de validação.
- `docs/GLOSSARY.md`: glossário.

## Regras de rigor

- Profit One é requisito de aceitação, não uma opção futura.
- Não depender de funções exclusivas do Pro/Ultra/Scalper no núcleo.
- Não inferir intenção/manipulação pelo gráfico.
- Não confundir volume, Trade Delta, Cumulative Delta e OFI.
- Não chamar snapshot L1 de OFI completo.
- Não usar VIX como gatilho isolado.
- Não misturar sessões nas estatísticas com reinício diário.
- Sem look-ahead, repainting ou otimização no conjunto final de teste.
- Registrar fontes, versão, limitações, parâmetros e resultados negativos.
- Não declarar rentabilidade sem validação reproduzível.

## Estado atual

Governança e documentação inicial estabelecidas. A pesquisa de microestrutura está em andamento. O requisito Profit One foi elevado a critério obrigatório. O modelo matemático inicial e a matriz de testes foram registrados. Ainda não há implementação compilada nem teste de compatibilidade realizado na plataforma.
