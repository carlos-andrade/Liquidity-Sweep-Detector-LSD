# Caderno de Investigação — Liquidity Sweep Detector

**Versão:** 0.1.0  
**Última atualização:** 2026-12-06

Este documento separa conceitos conhecidos, hipóteses do projeto e perguntas ainda abertas. Não é uma revisão bibliográfica concluída.

## 1. Terminologia operacional

### Caça-stop

Expressão informal usada por traders para descrever movimentos que atravessam regiões onde ordens stop podem estar concentradas e que podem gerar execução adicional. O gráfico não permite provar, por si só, que houve intenção deliberada de um participante específico.

### Liquidity sweep

Violação de uma referência de preço onde se presume haver liquidez potencial, como topo/fundo anterior, seguida ou não de retorno à faixa anterior. No LSD, a violação é o evento; o retorno é uma observação posterior.

### Buy-side liquidity (BSL)

Liquidez potencial acima de máximas relevantes, frequentemente associada a stops de posições vendidas e ordens de rompimento.

### Sell-side liquidity (SSL)

Liquidez potencial abaixo de mínimas relevantes, frequentemente associada a stops de posições compradas e ordens de rompimento.

### Reclaim

Retorno do preço para o lado anterior de uma referência depois de tê-la violado.

### Acceptance

Evidência de permanência/negociação sustentada além da referência. A definição quantitativa precisa ser fixada por janela, preço e dados disponíveis.

### Absorção

Hipótese de que fluxo agressor é contrabalançado por liquidez passiva, de modo que volume agressor relevante produz deslocamento de preço limitado. Não pode ser inferida apenas de uma divergência visual.

## 2. Hipóteses iniciais a testar

- H1: varreduras de níveis previamente definidos apresentam distribuição de retorno posterior diferente de eventos de rompimento sem varredura/reclaim.
- H2: a relação entre volume agressor e deslocamento de preço ajuda a distinguir reclaim de continuação.
- H3: contexto VWAP pode melhorar a segmentação de resultados, mas seu ganho incremental precisa ser medido.
- H4: padrões variam por horário, regime de volatilidade e proximidade de eventos macroeconômicos.
- H5: uma classificação baseada em regras transparentes será mais auditável do que um score único opaco.

Nenhuma hipótese está confirmada.

## 3. Indicadores e variáveis candidatas

### Volume financeiro

Pode mostrar intensidade econômica negociada, mas precisa ser interpretado com preço, número de negócios e liquidez. Volume alto não prova compra institucional nem absorção.

### Cumulative Delta

Acumula diferença entre volume agressor comprador e vendedor segundo a classificação da fonte. A qualidade depende do feed e do método de classificação. Divergência preço-delta é uma evidência candidata, não conclusão.

### VWAP

Referência de preço ponderada por volume. Usar como contexto de localização e recuperação/rejeição, não como prova de caça-stop.

### VIX

Índice de volatilidade implícita de opções do S&P 500. Pode contextualizar regime global de risco, mas não representa diretamente volatilidade, fluxo ou liquidez do WINFUT. Considerar horário do dado e alinhamento temporal.

### Estrutura de preço

Máximas/mínimas da sessão e anteriores, pivôs e igualdade de extremos. Regras devem evitar repainting e pivôs conhecidos apenas retrospectivamente.

## 4. Exemplo conceitual

1. Uma mínima anterior é registrada antes do evento.
2. O preço negocia abaixo dela por excursão mensurável.
3. O evento é marcado como sweep candidato.
4. Mede-se volume, agressão e deslocamento durante a excursão.
5. Observa-se se o preço recupera a mínima.
6. Procura-se confirmação estrutural dentro de janela definida.
7. Classifica-se como reversão confirmada, continuação, ausência de confirmação ou expiração.

Este exemplo descreve uma sequência de observação, não uma regra de entrada pronta.

## 5. Riscos de pesquisa

- Viés de seleção de níveis depois de observar o movimento.
- Look-ahead em pivôs e máximas/mínimas de sessão.
- Confundir maior volume com maior agressão ou absorção.
- Ignorar custos, spread e slippage.
- Otimização excessiva de limiares.
- Regimes e horários diferentes misturados na mesma amostra.
- Dados de agressão incompletos ou inconsistentes.
- VIX com timestamp/horário incompatível com o mercado analisado.
- Survivorship e mudanças de especificação/contrato.

## 6. Questões em aberto

- Quais fontes oferecem negócios, volume financeiro e lado agressor confiáveis para WINFUT?
- O Profit One/Pro expõe os dados necessários em NTSL, ou parte da análise precisará ocorrer externamente?
- Como definir igualdade de topos/fundos sem ajustar a tolerância ao resultado?
- Qual janela de reclaim faz sentido em diferentes períodos e regimes?
- Qual definição de aceitação é robusta a ruído intraday?
- Como construir amostra fora da amostra e walk-forward?
- Como lidar com rolagem de contratos e continuidade histórica?

## 7. Trilha de fontes a pesquisar

A investigação deverá priorizar documentação primária e literatura de microestrutura:
- documentação da B3 sobre contratos, dados de mercado e metodologia de negociação;
- documentação oficial Nelogica/Profit sobre dados e funções disponíveis;
- documentação Cboe para metodologia e interpretação do VIX;
- literatura acadêmica sobre price impact, order flow imbalance, market depth e execução;
- documentação do fornecedor de dados utilizado para agressão e volume.

Registrar em cada referência: título, autor/entidade, URL, data de publicação/versão, data de consulta, afirmações suportadas e limitações. Nenhuma fonte foi ainda validada neste documento.
