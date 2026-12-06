# Requisitos de Dados — LSD

**Versão:** 0.3.0  
**Data:** 2026-12-06  
**Plataforma mínima:** Profit One

## 1. Princípio

O LSD-CORE-ONE deve funcionar no Profit One sem depender de funções exclusivas do Pro, Ultra ou Scalper. O Manual NTSL 4.4 documenta Trades, FinancialVol e VWAP diária em todas as versões (com exceções de outros produtos explicitadas no manual); a instalação real deve confirmar a compilação e os valores.

## 2. Níveis de dados

| Tier | Dados | Capacidade |
|---|---|---|
| T0 — BAR | OHLC, Quantity/quantidade, Volume/financeiro e ordenação temporal | Sweep, excursão, reclaim, acceptance e estrutura |
| T1 — CORE-ONE | T0 + Trades + FinancialVol + VWAP diária | Atividade, volume financeiro e contexto VWAP |
| T2 — L1 SNAPSHOT | T1 + melhor bid/ask, tamanho e spread | Spread e contexto do topo; OFI só com sequência temporal adequada |
| T3 — CLASSIFIED FLOW | T0/T1 + agressão classificada | Trade Delta e Cumulative Delta; extensão Pro/Ultra/Scalper |
| T4 — ORDER EVENTS | eventos sequenciais de livro e profundidade | OFI mais completo e pesquisa avançada |

A tier indica capacidade observacional, não confiança estatística.

## 3. Dados do núcleo Profit One

- OHLC/preço e ordenação temporal;
- `Quantity` (contratos por candle) e/ou `QuantityVol(False, False)` (volume quantidade);
- tick size do contrato;
- Trades(), documentada em todas as versões;
- `Volume` (série financeira) e `FinancialVol(False, False)` (função financeira com opções explícitas);
- VWAP(1), documentada em todas as versões exceto Vector Basic e BA One;
- sessão operacional e regra de reinício diário.

A confirmação final depende de compilar e comparar as funções na instalação Profit One utilizada.

## 4. Dados L1

O manual documenta AskPrice, BidPrice, AskSize, BidSize e BookSpread em todas as versões. Após validação:
- spread pode ser usado como contexto;
- tamanhos no topo podem ser registrados como snapshots;
- OFI só pode ser calculado se as atualizações sequenciais forem suficientes e confiáveis.

Não chamar desequilíbrio estático de tamanho de OFI.

## 5. Extensões em produtos superiores

### Agressão / Delta

O manual NTSL 4.4 lista AgressionVolBuy, AgressionVolSell, AgressionVolBalance e AccAgressSaldo para Pro, Ultra ou módulo Scalper. Essas funções não são dependências do núcleo Profit One.

### Volume por preço

VolumeAtPrice é extensão dependente de Profit Ultra/Automação Premium ou superior segundo a auditoria do manual. Não é necessário à V1-One.

## 6. Distinções conceituais

- **Quantity / QuantityVol:** quantidade de contratos/títulos negociados; não identifica agressor.
- **Volume / FinancialVol:** volume financeiro; não identifica agressor.
- **Trades:** número de negócios; não identifica direção.
- **Trade Delta:** agressão compradora menos agressão vendedora, segundo classificação do feed.
- **Cumulative Delta:** acumulação do Trade Delta na janela definida.
- **OFI:** desequilíbrio de eventos de oferta/demanda no melhor bid/ask; requer sequência de alterações.
- **Profundidade:** quantidade disponível em níveis do livro; snapshots isolados não revelam cancelamento/reposição.

## 7. Degradação controlada

Sem Trades:
- manter núcleo com OHLC, volume e FinancialVol, se disponível;
- marcar contagem de negócios como indisponível.

Sem FinancialVol:
- avaliar a série `Volume` como fonte financeira alternativa após comparação;
- marcar volume financeiro como indisponível se ambas as fontes falharem.

Sem Quantity/QuantityVol:
- manter apenas preço e volume financeiro;
- desativar métricas normalizadas por contratos e VWAP própria ponderada por quantidade, até existir peso quantitativo confiável.

Sem VWAP:
- manter estrutura e volume;
- marcar contexto VWAP indisponível.

Sem L1:
- manter núcleo;
- não calcular OFI.

Sem agressão:
- não inferir Delta ou absorção;
- classificar apenas a evidência estrutural e de volume.

## 8. Regra de sessão

Todos os acumuladores, médias, baselines, estados e janelas do núcleo iniciam na abertura da sessão operacional do dia. Não misturar estatísticas do dia anterior com o atual. VWAP(1) deve ser comparada com a sessão operacional real e validada quanto ao reset.

## 9. Sincronização e qualidade

Registrar versão/build do Profit, produto/licença, feed, ativo, timezone, sessão, frequência de atualização, lacunas, convenção de agressor, rolagem do contrato e restrições de uso/armazenamento.

## 10. WINFUT

A normalização deve utilizar o tick size vigente e a especificação oficial do contrato WIN. Não transportar parâmetros do WIN para WDO, ações ou criptoativos sem validação própria.

Fonte B3: https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/renda-variavel/futuro-mini-de-ibovespa.htm
