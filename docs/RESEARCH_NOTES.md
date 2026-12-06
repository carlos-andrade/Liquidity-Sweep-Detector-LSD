# Caderno de Investigação — Liquidity Sweep Detector

**Versão:** 0.3.0  
**Última atualização:** 2026-12-06  
**Plataforma mínima:** Profit One

## 1. Terminologia operacional

### Caça-stop

Expressão informal para movimento que atravessa regiões onde stops podem estar concentrados e gerar fluxo adicional. O gráfico não prova intenção deliberada de qualquer participante.

### Liquidity sweep

Violação mensurável de uma referência conhecida previamente. No LSD, a violação é o evento; reclaim e reversão são eventos posteriores.

### BSL / SSL

BSL (Buy-Side Liquidity): liquidez potencial acima de máximas relevantes. SSL (Sell-Side Liquidity): liquidez potencial abaixo de mínimas relevantes. São hipóteses sobre concentração potencial, não inventário observado de stops.

### Reclaim / Acceptance

Reclaim: retorno para o lado anterior do nível. Acceptance: permanência/negociação sustentada além do nível segundo regra explícita. São classificações distintas.

### Absorção

Hipótese de fluxo agressor contrabalançado por liquidez passiva, com impacto limitado no preço. Não pode ser comprovada por volume total ou divergência visual isolada.

## 2. Evidência acadêmica sobre stop-loss

Carol L. Osler, Federal Reserve Bank of New York Staff Report No. 150 (2002), investigou cotações cambiais de alta frequência e encontrou evidências compatíveis com ordens stop contribuindo para movimentos rápidos e autorreforçados (price cascades). O estudo é do mercado cambial e não prova que o mesmo efeito, magnitude ou padrão ocorra no WINFUT.

Referências:
- https://www.newyorkfed.org/research/staff_reports/sr150.html
- Journal of International Money and Finance, 24(2), 2005, pp. 219–241, DOI 10.1016/j.jimonfin.2004.12.002.

Osler também estudou agrupamento de ordens stop-loss e take-profit próximo a números redondos em dados de uma instituição cambial. A extrapolação para futuros B3 deve ser testada, não presumida:
- https://www.newyorkfed.org/research/staff_reports/sr125.html
- Journal of Finance, 58(5), 2003, DOI 10.1111/1540-6261.00588.

## 3. Evidência acadêmica sobre OFI

Cont, Kukanov e Stoikov, “The Price Impact of Order Book Events”, Journal of Financial Econometrics, 12(1), 2014, pp. 47–88, estudam eventos de livro (ordens limitadas, ordens a mercado e cancelamentos) em ações dos EUA. O artigo relaciona OFI no melhor bid/ask a variações de preço em horizontes curtos e mostra que o impacto depende da profundidade.

Referências:
- https://academic.oup.com/jfec/article-abstract/12/1/47/816163
- https://doi.org/10.1093/jjfinec/nbt003

Implicação para o LSD: Trade Delta e OFI são variáveis diferentes. OFI não pode ser calculado a partir de uma fotografia isolada de bid/ask.

## 4. Evidência documental NTSL 4.4

O manual NTSL 4.4, disponível na biblioteca do projeto, documenta:
- Trades() em todas as versões;
- FinancialVol() em todas as versões;
- VWAP(1) em todas as versões, exceto Vector Basic e BA One;
- funções Ask/Bid, Size e BookSpread em todas as versões;
- funções AgressionVolBuy/Sell e outras de agressão para Pro, Ultra ou módulo Scalper;
- VolumeAtPrice para Profit Ultra/Automação Premium ou superior.

Essas classificações são documentais; a compilação e execução no build Profit One do usuário ainda precisam ser comprovadas.

## 5. Plataforma: requisito Profit One

O projeto exige Profit One como plataforma mínima. A arquitetura anterior orientada ao Pro foi substituída.

Núcleo:
- preço/OHLC;
- quantidade negociada (Quantity/QuantityVol), após validação;
- volume financeiro (Volume/FinancialVol) e número de negócios, quando compilados;
- VWAP diária, após validar sessão;
- estrutura intraday;
- excursão em ticks;
- reclaim, acceptance e confirmação.

Extensões:
- Delta/agressão: Pro/Ultra/Scalper, conforme licença;
- VolumeAtPrice: Ultra/Automação Premium;
- OFI: depende de eventos sequenciais de livro; não assumir disponibilidade pela existência de Bid/Ask.

Fontes oficiais Nelogica:
- https://ajuda.nelogica.com.br/hc/pt-br/articles/360046443212-Documentação-NTSL-Compilado-de-funções-e-instruções-de-usabilidade
- https://ajuda.nelogica.com.br/hc/pt-br/articles/9165042993691-Editor-de-Estratégias-Crie-estratégias-próprias-através-do-Profit

## 6. Abertura da sessão WINFUT

A B3 informa início da negociação normal do Futuro Mini de Ibovespa (WIN) às 09:00. A pré-abertura começa cinco minutos antes. Para a V1, o ponto zero matemático será 09:00 BRT; dados de pré-abertura não entram nos acumuladores do LSD.

Fonte B3:
- https://www.b3.com.br/data/files/BE/16/C1/59/2F881A10F75B881AAC094EA8/OC%20055-2026-VNC%20NOVOS%20HORARIOS%20DE%20NEGOCIACAO_PT.pdf
- https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/renda-variavel/mercado-de-acoes/futuro-de-ibovespa.htm

A regra será revalidada se a B3 alterar o horário ou houver sessão especial.

## 7. Hipóteses a testar

- H1: sweeps intraday com reclaim têm distribuição de retorno posterior diferente de rompimentos com acceptance.
- H2: excursão em ticks, tempo fora do nível e velocidade de retorno ajudam a separar reversão de continuação.
- H3: volume relativo intrassessão acrescenta informação além da estrutura de preço.
- H4: Delta, quando disponível, acrescenta informação incremental ao núcleo One.
- H5: contexto VWAP melhora a segmentação, mas seu ganho precisa ser medido.
- H6: resultados dependem do horário, regime de volatilidade e proximidade de eventos macroeconômicos.

Nenhuma hipótese está confirmada.

## 8. Regra de sessão

Todos os acumuladores, médias, baselines, estados transitórios e referências automáticas da V1 iniciam às 09:00 BRT. Não importar estatísticas nem níveis do dia anterior para o cálculo V1. A inclusão futura de referências históricas exigirá decisão e especificação próprias.

## 9. Riscos de pesquisa

- viés de seleção de níveis após observar o movimento;
- look-ahead em pivôs e extremos;
- ambiguidade intrabar com OHLC;
- confundir quantidade negociada, volume financeiro e número de negócios;
- confundir volume com agressão/absorção;
- usar baseline de volume sem controlar horário;
- ignorar custos, spread e slippage;
- otimização excessiva;
- mistura de sessões;
- qualidade desigual do feed;
- extrapolação de estudos FX/EUA para WINFUT.

## 10. Perguntas abertas

- Quais funções básicas e VWAP compilam na instalação Profit One do usuário?
- Qual build e feed estão em uso?
- O Profit One fornece atualização sequencial de Bid/Ask dentro de indicador NTSL?
- O Editor permite construir e testar o indicador em replay com a mesma semântica?
- Como tratar barras que atravessam o nível e fecham de volta sem conhecer a ordem intrabar?
- A VWAP(1) nativa respeita o ponto de início operacional às 09:00?

## 11. Registro das fontes

Cada referência futura deverá registrar entidade/autores, título, ano, URL, data de consulta, mercado estudado, resultado relevante e limite de extrapolação.
