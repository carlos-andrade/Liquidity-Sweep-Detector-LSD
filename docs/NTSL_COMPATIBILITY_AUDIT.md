# Auditoria de Compatibilidade NTSL — LSD

**Fonte:** ManualNTSL_VERSÃO 4.4 — 03-08-2026  
**Data da auditoria documental:** 2026-12-06  
**Plataforma-alvo considerada:** Profit Pro  
**Estado:** compatibilidade documental parcial; compilação e execução ainda não testadas

## 1. Resultado executivo

O manual NTSL 4.4 documenta funções úteis para a arquitetura LSD e indica que algumas funções de agressão estão disponíveis no Profit Pro ou Ultra, sem exigir necessariamente o módulo Scalper. Também documenta funções de melhor bid/ask, tamanho no topo do livro, spread e VWAP.

Isso permite planejar um primeiro protótipo com preço, agressão, VWAP e fotografia do topo do livro. **Não comprova acesso histórico completo a eventos de livro, profundidade L2, cancelamentos ou OFI acadêmico integral.**

## 2. Matriz de funções identificadas

| Função | Uso potencial no LSD | Disponibilidade no manual 4.4 | Observação |
|---|---|---|---|
| `AccAgressSaldo(Tipo)` | Saldo acumulado de agressão | Pro, Ultra ou módulo Scalper | Tipo 0 financeiro, 1 quantidade, 2 negócios |
| `AgressionVolBalance()` | Saldo/acúmulo de agressão | Pro, Ultra ou módulo Scalper | Confirmar semântica e reset no teste |
| `AgressionVolBuy()` | Volume agressor comprador | Pro, Ultra ou módulo Scalper | Unidade/periodicidade devem ser verificadas |
| `AgressionVolSell()` | Volume agressor vendedor | Pro, Ultra ou módulo Scalper | Unidade/periodicidade devem ser verificadas |
| `VWAP(1)` | VWAP diária | Todas, exceto Vector Basic e BA One | Diário; confirmar sessão e reinício |
| `VWAPDate(Data, Time)` | VWAP desde data/hora | Todas, exceto Vector Basic e BA One | Manual exige Data constante |
| `Trades()` | Número de negócios | Todas | Métrica de atividade |
| `AskPrice()` | Melhor preço de venda | Todas | Topo do livro |
| `AskSize()` | Quantidade na melhor oferta de venda | Todas | Topo do livro |
| `BidPrice()` | Melhor preço de compra | Todas | Topo do livro |
| `BidSize()` | Quantidade na melhor oferta de compra | Todas | Topo do livro |
| `BookSpread()` | Diferença entre melhor venda e compra | Todas | Spread do topo |
| `BuyOfferCount(Ativo, Níveis)` | Contagem de ofertas de compra | Todas | Não confundir contagem de ofertas com quantidade total |
| `VolumeAtPrice(...)` | Volume negociado em preço específico | Profit Ultra e Automações Premium ou superior | Manual alerta que histórico de Volume Profile é limitado; não assumir adequado a backtest longo |

## 3. Consequências para o desenho

### 3.1 Trade Delta

O manual apresenta funções de agressão compradora, vendedora e saldo. Em princípio, isso permite estudar um delta por período. Antes de calcular um delta próprio, devemos testar se as funções individuais e o saldo acumulado têm exatamente a mesma convenção, unidade, janela e reset.

Não somar `AgressionVolBalance()` a `AccAgressSaldo()` como se fossem variáveis independentes.

### 3.2 VWAP

A função `VWAP(1)` é candidata para contexto diário. O manual também descreve `VWAPDate(Data, Time)`, mas a data deve ser constante. A regra exata de sessão, horário e reinício precisa ser testada na plataforma. A especificação do LSD não deve assumir que a VWAP diária do indicador coincide necessariamente com a sessão operacional pretendida sem conferência.

### 3.3 Livro de ofertas

As funções Ask/Bid Price, Ask/Bid Size e BookSpread permitem observar o melhor nível de cada lado. Isso caracteriza acesso a dados L1 no contexto documentado.

O manual também descreve BuyOfferCount com número de níveis, mas contagem de ofertas não equivale a profundidade agregada por preço nem a histórico de eventos.

Não declarar OFI completo com base apenas em snapshots L1 esparsos. Para OFI, precisamos de amostras sequenciais confiáveis e uma fórmula compatível com os eventos efetivamente observados.

### 3.4 Volume por preço

A função VolumeAtPrice é documentada como exclusiva de Profit Ultra e Automações Premium ou superior, e o manual alerta que o histórico do Volume Profile não é extenso. Portanto, não será dependência da primeira versão destinada ao Profit Pro.

## 4. Arquitetura viável por níveis

### LSD-PRO / protótipo base

- OHLC/preço e volume de candles;
- Trades;
- agressão compradora, vendedora e saldo, se habilitados na licença;
- VWAP diária;
- melhor bid/ask, quantidades e spread em tempo real, conforme disponibilidade.

### LSD-BOOK / extensão de microestrutura

- coleta sequencial de snapshots L1;
- medição de alterações de bid/ask e quantidades;
- cálculo de OFI L1 aproximado, com limitações documentadas;
- validação da frequência e qualidade de atualização.

### LSD-L2 / pesquisa avançada

- profundidade em múltiplos níveis;
- eventos de adição, execução e cancelamento;
- reconstrução de livro, se a fonte permitir;
- OFI por níveis e métricas de reposição/retirada de liquidez.

Não há comprovação documental nesta auditoria de que NTSL exponha todos os dados necessários à camada L2 ou aos eventos completos do livro.

## 5. Testes obrigatórios na instalação do Profit Pro

1. Compilar script mínimo para cada função listada.
2. Conferir se as funções de agressão estão habilitadas na licença/versão.
3. Comparar saldo de agressão com compra menos venda, na mesma unidade e janela.
4. Verificar reset intraday e comportamento na abertura da sessão.
5. Verificar se valores de agressão atualizam tick a tick ou apenas por candle.
6. Verificar se Ask/Bid Price, Size e BookSpread atualizam em tempo real no gráfico e em automação.
7. Testar comportamento em replay e histórico.
8. Registrar diferenças entre gráfico temporal, range e outros tipos de gráfico.
9. Confirmar que não há dependência de módulo Scalper para as funções necessárias no Pro.

## 6. Restrições conhecidas

- A documentação lista disponibilidade por produto, mas a licença efetiva do usuário precisa ser confirmada na instalação.
- A documentação de funções não garante qualidade, granularidade ou histórico do feed contratado.
- L1 não equivale a L2.
- Cumulative Delta/Trade Delta não equivale a OFI.
- VolumeAtPrice não será requisito da V1-Pro por ser restrito ao Ultra e ter limitação de histórico descrita no manual.
- Nenhuma função foi compilada ou executada nesta etapa.

## 7. Decisão

**Decisão:** seguir com protótipo documental direcionado ao Profit Pro, priorizando funções documentadas como Pro/Ultra ou todas as versões. Manter OFI L1 como hipótese experimental até testar atualização temporal dos campos do livro. Manter L2 fora do escopo obrigatório da V1 até comprovar fonte e acesso.

## 8. Fonte primária

ManualNTSL_VERSÃO 4.4 — 03-08-2026.pdf, documentação do Módulo Estratégias, especialmente seções de funções de indicadores, agressão, VWAP, volume e funções de livro. Documento localizado na biblioteca de arquivos do projeto do usuário.
