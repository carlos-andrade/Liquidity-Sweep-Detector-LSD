# Caderno de Investigação — Liquidity Sweep Detector

**Versão:** 0.2.0  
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

Carol L. Osler, Federal Reserve Bank of New York Staff Report No. 150 (2002), investigou cotações cambiais de alta frequência e encontrou evidências compatíveis com ordens stop contribuindo para movimentos rápidos e autorreforçados (*price cascades*). O estudo é do mercado cambial e não prova que o mesmo efeito, magnitude ou padrão ocorra no WINFUT.

Referência primária:
- https://www.newyorkfed.org/research/staff_reports/sr150.html
- Publicação posterior: Journal of International Money and Finance, 24(2), 2005, pp. 219–241, DOI 10.1016/j.jimonfin.2004.12.002.

Osler também estudou agrupamento de ordens stop-loss e take-profit próximo a números redondos em dados de uma instituição cambial. A extrapolação para futuros B3 deve ser testada, não presumida:
- https://www.newyorkfed.org/research/staff_reports/sr125.html
- Journal of Finance, 58(5), 2003, DOI 10.1111/1540-6261.00588.

## 3. Evidência acadêmica sobre OFI

Cont, Kukanov e Stoikov, “The Price Impact of Order Book Events”, Journal of Financial Econometrics, 12(1), 2014, pp. 47–88, estudam eventos de livro (ordens limitadas, ordens a mercado e cancelamentos) em ações dos EUA. O artigo relaciona OFI no melhor bid/ask a variações de preço em horizontes curtos e mostra que o impacto depende da profundidade.

Referências:
- https://academic.oup.com/jfec/article-abstract/12/1/47/816163
- https://doi.org/10.1093/jjfinec/nbt003

Implicação para o LSD: Trade Delta e OFI são variáveis diferentes. OFI não pode ser calculado a partir de uma fotografia isolada de bid/ask.

## 4. Plataforma: requisito Profit One

O projeto foi corrigido para exigir Profit One como plataforma mínima. A arquitetura anterior orientada ao Pro foi substituída.

### Núcleo obrigatório One

- preço/OHLC;
- volume;
- referência e estrutura intraday;
- excursão em ticks;
- reclaim e acceptance;
- confirmação estrutural;
- reinício diário de estado e acumuladores.

VWAP, Trades e L1 só entram no núcleo após compilação e teste na versão/licença One efetivamente utilizada.

### Extensões

- Delta/agressão: funções documentadas no Manual NTSL 4.4 como Pro, Ultra ou módulo Scalper; não são requisito do One.
- VolumeAtPrice: extensão documentada para Ultra/Automação Premium ou superior.
- OFI: depende de eventos sequenciais de livro; não assumir disponibilidade pela existência de Bid/Ask.

Fontes oficiais Nelogica:
- https://ajuda.nelogica.com.br/hc/pt-br/articles/360046443212-Documentação-NTSL-Compilado-de-funções-e-instruções-de-usabilidade
- https://ajuda.nelogica.com.br/hc/pt-br/articles/9165042993691-Editor-de-Estratégias-Crie-estratégias-próprias-através-do-Profit

## 5. Hipóteses a testar

- H1: sweeps intraday com reclaim têm distribuição de retorno posterior diferente de rompimentos com acceptance.
- H2: excursão em ticks, tempo fora do nível e velocidade de retorno ajudam a separar reversão de continuação.
- H3: volume relativo intrassessão acrescenta informação além da estrutura de preço.
- H4: Delta, quando disponível, acrescenta informação incremental ao núcleo One.
- H5: contexto VWAP melhora a segmentação, mas seu ganho precisa ser medido.
- H6: resultados dependem do horário, regime de volatilidade e proximidade de eventos macroeconômicos.

Nenhuma hipótese está confirmada.

## 6. Regra de sessão

Todos os acumuladores, médias, baselines, estados transitórios e referências automáticas da V1 iniciam na abertura da sessão operacional. Não importar estatísticas nem níveis do dia anterior para o cálculo V1. A inclusão futura de referências históricas exigirá decisão e especificação próprias.

## 7. Riscos de pesquisa

- viés de seleção de níveis após observar o movimento;
- look-ahead em pivôs e extremos;
- ambiguidade intrabar com OHLC;
- confundir volume com agressão/absorção;
- usar baseline de volume sem controlar horário;
- ignorar custos, spread e slippage;
- otimização excessiva;
- mistura de sessões;
- qualidade desigual do feed;
- extrapolação de estudos FX/EUA para WINFUT.

## 8. Perguntas abertas

- Quais funções básicas e VWAP compilam na instalação Profit One do usuário?
- Qual build e feed estão em uso?
- O Profit One fornece atualização sequencial de Bid/Ask dentro de indicador NTSL?
- O Editor permite construir e testar o indicador em replay com a mesma semântica?
- Como tratar barras que atravessam o nível e fecham de volta sem conhecer a ordem intrabar?
- Qual definição de sessão e leilões será adotada para WINFUT?

## 9. Registro das fontes

Cada referência futura deverá registrar entidade/autores, título, ano, URL, data de consulta, mercado estudado, resultado relevante e limite de extrapolação.
