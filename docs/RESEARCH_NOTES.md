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


## 8. Achados da primeira rodada de pesquisa — 2026-12-06

### 8.1 Evidência empírica sobre stops e cascatas

Carol L. Osler, em estudo publicado pelo Federal Reserve Bank of New York (Staff Report 150, julho de 2002), analisou dados intradiários de câmbio e encontrou evidências de que ordens stop-loss podem contribuir para movimentos rápidos e autorreforçados (*price cascades*). O relatório descreve movimentos mais rápidos em níveis onde ordens stop estavam documentadamente agrupadas e respostas mais fortes/duradouras do que as associadas a take-profit.

**Limite de inferência:** a evidência vem do mercado cambial e de dados de ordens de uma instituição/dealer; não prova que o mesmo padrão, magnitude ou localização de stops exista no WINFUT. Serve como fundamento microestrutural para formular hipóteses, não como validação direta do indicador na B3.

Referência: https://www.newyorkfed.org/research/staff_reports/sr150.html

Carol L. Osler, *Currency Orders and Exchange Rate Dynamics: An Explanation for the Predictive Success of Technical Analysis*, The Journal of Finance, 58(5), 1791–1819 (2003), documenta agrupamento de ordens stop-loss e take-profit em torno de níveis de preço no mercado de câmbio. O resultado sustenta a plausibilidade de concentração de ordens em certas referências, mas não autoriza assumir que máximas/mínimas visíveis representem pools observáveis de stops no mercado futuro brasileiro.

Referência: https://doi.org/10.1111/1540-6261.00588

### 8.2 Fluxo de ordens, profundidade e impacto no preço

Cont, Kukanov e Stoikov, *The Price Impact of Order Book Events*, Journal of Financial Econometrics, 12(1), 47–88 (2014), estudam eventos do livro de ofertas e mostram que, em intervalos curtos e na amostra estudada de ações dos EUA, mudanças de preço se relacionam fortemente com Order Flow Imbalance (OFI) no melhor bid/ask; a inclinação da relação é inversamente relacionada à profundidade do livro.

Implicação para o LSD: **trade delta e OFI não são a mesma variável**. Cumulative Delta resume agressões compradoras menos vendedoras; OFI incorpora alterações de oferta/demanda no topo do livro, incluindo eventos de ordens e cancelamentos, conforme a definição utilizada. Se a infraestrutura de dados permitir, OFI e profundidade podem ser variáveis mais próximas da microestrutura de execução do que volume negociado isolado.

**Limite de inferência:** o estudo usa ações listadas nos EUA. A relação precisa ser testada novamente em WINFUT, com seus próprios dados, tick, horários e dinâmica de livro.

Referência: https://doi.org/10.1093/jjfinec/nbt003  
Preprint: https://arxiv.org/abs/1011.6402

### 8.3 O que a documentação da Nelogica confirma — e o que não confirma

A Central de Ajuda da Nelogica descreve o Cumulative Delta como saldo líquido de agressões por período e informa opções de visualização por quantidade, financeiro e número de negócios.

Referência: https://ajuda.nelogica.com.br/hc/pt-br/articles/360048688752-Cumulative-Delta

Isso confirma a existência do conceito/visualização na plataforma, mas **não confirma** que todas essas séries estejam expostas diretamente à NTSL, em todos os módulos e versões, nem que seja possível reconstruir OFI ou profundidade histórica por código. Essa disponibilidade deverá ser testada na documentação NTSL e em prova de conceito separada.

### 8.4 Parâmetros oficiais do WIN

A página de produto da B3 informa, para o Futuro Mini de Ibovespa (WIN), valor de R$ 0,20 por ponto e variação mínima de apregoação de 5 pontos. O contrato é cotado em pontos e possui lote padrão de um contrato.

Referência: https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/renda-variavel/futuro-mini-de-ibovespa.htm

Consequência de modelagem: quando o LSD for parametrizado para WIN, a excursão e as tolerâncias devem ser representadas em ticks válidos do instrumento. Não usar tolerância em pontos arbitrária sem normalização e validação. Os parâmetros devem permanecer configuráveis por ativo e contrato.

### 8.5 Papel correto do VIX

A Cboe define o VIX como medida da volatilidade esperada pelo mercado para o S&P 500 em horizonte aproximado de 30 dias, inferida a partir de preços de opções SPX. Não é uma medida direta da volatilidade implícita do Ibovespa nem do WINFUT.

Referências:
- https://www.cboe.com/tradable_products/vix/faqs
- https://cdn.cboe.com/api/global/us_indices/governance/VIX_Methodology.pdf

Decisão de pesquisa: o VIX será variável externa de regime/contexto, nunca requisito obrigatório para detectar sweep, absorção ou reversão no WINFUT. A sua utilidade incremental deve ser medida contra métricas locais de volatilidade do próprio contrato. Alinhamento de horário, atraso e disponibilidade da série devem ser registrados.

## 9. Conclusões técnicas preliminares

1. A literatura sustenta a plausibilidade de cascatas de preço associadas a stops, mas não valida automaticamente o padrão em WINFUT.
2. Uma varredura de liquidez é um evento de preço observável; a existência e a intenção de stops específicos não são observáveis no gráfico comum.
3. Cumulative Delta deve ser tratado como agressão líquida classificada pela fonte, não como leitura completa do livro.
4. OFI, spread e profundidade podem acrescentar informação; dependem de dados de book com qualidade e granularidade adequadas.
5. Volume alto não prova absorção. A hipótese exige comparar fluxo agressor com deslocamento e evolução da cotação.
6. VIX é contexto global de risco do S&P 500, não sensor direto do WINFUT.
7. A primeira versão de pesquisa deve priorizar dados nativos do WINFUT e só depois avaliar variáveis externas.

## 10. Decisões incorporadas à investigação

- Distinguir formalmente `TRADE_DELTA` de `ORDER_FLOW_IMBALANCE`.
- Registrar disponibilidade e qualidade de cada campo de dados.
- Não rotular evento como "caça-stop comprovado"; usar "sweep candidato".
- Separar a marcação do nível, a violação, o reclaim, a absorção provável e a confirmação.
- Tratar evidência de FX e ações norte-americanas como literatura de referência, não como evidência empírica específica da B3.

## 11. Referências consultadas nesta rodada

1. Osler, C. L. (2002). *Stop-Loss Orders and Price Cascades in Currency Markets*. Federal Reserve Bank of New York, Staff Report 150. https://www.newyorkfed.org/research/staff_reports/sr150.html
2. Osler, C. L. (2003). *Currency Orders and Exchange Rate Dynamics: An Explanation for the Predictive Success of Technical Analysis*. The Journal of Finance, 58(5), 1791–1819. https://doi.org/10.1111/1540-6261.00588
3. Cont, R., Kukanov, A., & Stoikov, S. (2014). *The Price Impact of Order Book Events*. Journal of Financial Econometrics, 12(1), 47–88. https://doi.org/10.1093/jjfinec/nbt003
4. Nelogica. *Cumulative Delta*. https://ajuda.nelogica.com.br/hc/pt-br/articles/360048688752-Cumulative-Delta
5. B3. *Futuro Mini de Ibovespa*. https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/renda-variavel/futuro-mini-de-ibovespa.htm
6. Cboe. *VIX FAQ* e *VIX Methodology*. https://www.cboe.com/tradable_products/vix/faqs ; https://cdn.cboe.com/api/global/us_indices/governance/VIX_Methodology.pdf

Data de consulta das fontes: 2026-12-06.
