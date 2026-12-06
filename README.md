# Liquidity Sweep Detector (LSD)

**Projeto:** Liquidity Sweep Detector — LSD  
**Estado:** investigação e especificação inicial  
**Versão documental:** 0.1.0  
**Data de início:** 2026-12-06  
**Branch principal:** `main`

## Objetivo

Investigar, especificar e futuramente implementar um sistema de análise intraday capaz de:

1. Mapear regiões de liquidez potencial.
2. Detectar varreduras de liquidez (*liquidity sweeps*).
3. Avaliar evidências de absorção e exaustão do fluxo agressor.
4. Distinguir rejeição do nível rompido de aceitação/continuação.
5. Confirmar ou invalidar hipóteses de reversão após a varredura.

O projeto não presume que toda violação de máxima ou mínima seja manipulação. O termo **caça-stop** será tratado como expressão operacional informal; o sistema observará eventos de preço, volume, agressão e liquidez que possam ser medidos.

## Escopo inicial

- Mercado prioritário de estudo: contratos futuros da B3, especialmente WINFUT.
- Ambiente: intraday / Day Trade.
- Abordagem: sistema combinado, com detecção do evento e confirmação posterior.
- Plataforma-alvo a avaliar: Profit/Nelogica e linguagem NTSL, após validação das capacidades reais de dados e execução.
- Pesquisa quantitativa e validação histórica precedem qualquer sinal operacional.

## Princípio arquitetural aprovado

O LSD será dividido em três decisões independentes:

1. **Detecção de Liquidity Sweep:** identifica a violação de uma referência de liquidez e registra sua geometria.
2. **Evidência de absorção:** avalia se o fluxo agressor encontra resistência e se o deslocamento do preço é desproporcional ao volume negociado.
3. **Confirmação pós-sweep:** avalia recuperação/rejeição do nível, estrutura subsequente e contexto de mercado.

A saída combinada poderá classificar o evento como:

- `SWEEP_BULLISH_CANDIDATE`
- `SWEEP_BEARISH_CANDIDATE`
- `BREAKOUT_CONTINUATION`
- `NO_CONFIRMATION`
- `INVALIDATED`

Esses estados são rótulos de pesquisa, não recomendações automáticas de compra ou venda.

## Módulos previstos

| Módulo | Responsabilidade |
|---|---|
| Liquidity Mapping | Identificar máximas/mínimas anteriores, iguais, da sessão e outras referências configuradas |
| Sweep Detection | Detectar violação, excursão e retorno/aceitação além do nível |
| Volume Analysis | Medir volume financeiro, volume negociado e deslocamento por unidade de volume |
| Delta & Absorption | Analisar agressão compradora/vendedora, delta e possíveis padrões de absorção |
| VWAP Context | Medir distância, inclinação, recuperação e rejeição da VWAP |
| Volatility Context | Incorporar contexto de volatilidade; VIX como variável externa, não gatilho isolado |
| Reversal Confirmation | Confirmar ou invalidar a hipótese de reversão |
| Evaluation | Backtest, métricas, custos, estabilidade e análise fora da amostra |

## Regras de rigor

- Não inferir intenção de participantes a partir apenas do gráfico.
- Não chamar todo rompimento de caça-stop.
- Não tratar divergência de Cumulative Delta como prova isolada de absorção.
- Não usar VIX como confirmação direta do fluxo do WINFUT.
- Separar claramente observação, hipótese, confirmação e sinal.
- Incluir custos, slippage, liquidez, horário e eventos macroeconômicos na validação.
- Não declarar rentabilidade ou vantagem estatística sem evidência reproduzível.
- Registrar fontes, data de consulta, premissas, limitações e decisões de pesquisa.
- Nenhum parâmetro será considerado definitivo antes de teste.

## Estrutura documental

- `docs/ARCHITECTURE.md`: arquitetura funcional e fluxo de decisão.
- `docs/SPECIFICATION_V1.md`: requisitos e especificação funcional V1.
- `docs/RESEARCH_NOTES.md`: conceitos, hipóteses, achados e referências de pesquisa.
- `docs/DATA_REQUIREMENTS.md`: campos, hierarquia e qualidade dos dados necessários.
- `docs/NTSL_COMPATIBILITY_AUDIT.md`: auditoria documental das funções NTSL 4.4 para Profit Pro.
- `docs/VALIDATION_PLAN.md`: desenho de testes e critérios de validação.
- `docs/GLOSSARY.md`: vocabulário e definições operacionais.

## Estado atual

Aprovada a abordagem combinada: detectar a varredura, avaliar absorção e exigir confirmação pós-sweep. A primeira rodada de pesquisa documentou evidências acadêmicas sobre cascatas de stops, impacto de OFI, capacidades descritas pela Nelogica, especificações do WIN na B3 e o papel correto do VIX. A implementação ainda não foi iniciada. A disponibilidade documental de funções de agressão, VWAP e topo do livro foi identificada no manual NTSL 4.4; compilação, licença efetiva, atualização em tempo real e histórico permanecem pendentes de prova técnica.

## Próximas etapas

1. Auditar a documentação NTSL da versão de Profit utilizada.
2. Criar uma matriz de disponibilidade: candles, negócios, agressor, delta, bid/ask, profundidade, VWAP.
3. Formalizar matematicamente sweep, reclaim, acceptance e invalidação.
4. Definir protocolo de rotulagem e teste histórico sem look-ahead.
