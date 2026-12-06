# Requisitos de Dados — LSD

**Versão:** 0.2.0  
**Data:** 2026-12-06  
**Plataforma mínima:** Profit One

## 1. Princípio

O LSD-CORE-ONE deve funcionar sem dados exclusivos do Profit Pro ou Ultra. Dados opcionais enriquecem a classificação, mas sua ausência não pode desativar a detecção estrutural.

## 2. Níveis de dados

| Tier | Dados | Capacidade |
|---|---|---|
| T0 — BAR | OHLC, volume e timestamp/ordenação da barra | Sweep, excursão, reclaim, aceitação e confirmação estrutural |
| T1 — TRADE COUNT | T0 + número de negócios, se confirmado | Intensidade de atividade por barra |
| T2 — L1 SNAPSHOT | T1 + melhor bid/ask, tamanho e spread | Contexto L1; OFI somente se houver sequência temporal adequada |
| T3 — CLASSIFIED FLOW | T0 + agressão classificada | Trade Delta e Cumulative Delta; não é requisito Profit One |
| T4 — ORDER EVENTS | eventos sequenciais de livro e profundidade | OFI mais completo e pesquisa de microestrutura avançada |

A tier indica disponibilidade observacional, não confiança estatística.

## 3. Dados obrigatórios do núcleo Profit One

- série temporal de preço (OHLC ou equivalente);
- volume negociado;
- ordenação temporal sem look-ahead;
- tick size correto do contrato;
- limites de sessão e regra de reinício diário;
- referências calculadas apenas com dados conhecidos no instante.

## 4. Dados recomendados, sujeitos a teste no One

- Trades();
- VWAP(1);
- AskPrice(), BidPrice();
- AskSize(), BidSize();
- BookSpread().

A auditoria documental indica disponibilidade ampla para diversas funções, mas cada função deverá ser compilada e testada no build/licença efetivos.

## 5. Dados opcionais em produtos superiores

### Agressão / Delta

O manual NTSL 4.4 lista AgressionVolBuy, AgressionVolSell, AgressionVolBalance e AccAgressSaldo para Pro, Ultra ou módulo Scalper. Essas funções não podem ser dependências do núcleo Profit One.

Se disponíveis em Pro:
- verificar unidade e janela;
- comparar saldo com compra menos venda;
- verificar reset e atualização;
- documentar replay e limitações históricas.

### Volume por preço

VolumeAtPrice é extensão dependente de Profit Ultra/Automação Premium segundo a auditoria do manual. Não é necessário à V1-One.

## 6. Distinções conceituais

- **Volume:** quantidade negociada; não identifica agressor.
- **Trades:** número de negócios; não identifica direção.
- **Trade Delta:** agressão compradora menos agressão vendedora, segundo classificação do feed.
- **Cumulative Delta:** acumulação do Trade Delta na janela definida.
- **OFI:** desequilíbrio de eventos de oferta/demanda no melhor bid/ask; requer sequência de alterações.
- **Profundidade:** quantidade disponível em níveis do livro; snapshots isolados não revelam cancelamento/reposição.

## 7. Degradação controlada

Sem agressão:
- detectar sweep por preço;
- medir volume e deslocamento;
- classificar reclaim/aceitação;
- informar `FLOW_DATA_UNAVAILABLE`;
- não inferir absorção como fato.

Sem L1:
- manter o núcleo OHLCV;
- não calcular OFI;
- informar `BOOK_DATA_UNAVAILABLE`.

Sem VWAP:
- continuar com estrutura e volume;
- marcar contexto VWAP como indisponível;
- não fabricar uma VWAP por aproximação sem rotulá-la como cálculo próprio.

## 8. Sincronização e qualidade

Registrar:
- versão/build do Profit;
- produto e módulos licenciados;
- feed e ativo;
- timezone e sessão;
- frequência de atualização;
- lacunas e duplicatas;
- convenção de agressor, quando aplicável;
- rolagem do contrato;
- restrições de uso/armazenamento.

## 9. WINFUT

A normalização deve utilizar o tick size vigente e a especificação oficial do contrato WIN. Não transportar parâmetros do WIN para WDO, ações ou criptoativos sem validação própria.

Fonte B3: https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/renda-variavel/futuro-mini-de-ibovespa.htm
