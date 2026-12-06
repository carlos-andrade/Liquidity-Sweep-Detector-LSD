# Modelo Matemático V1 — Liquidity Sweep Detector

**Versão:** 0.2.0-DRAFT  
**Data:** 2026-12-06  
**Plataforma mínima:** Profit One  
**Ativo de referência:** WINFUT

Este documento define relações iniciais e não fixa limiares numéricos. Os parâmetros serão calibrados apenas em amostra de desenvolvimento e validados fora da amostra.

## 1. Convenções

- τ: tick size do contrato.
- R: preço da referência intraday.
- Ht, Lt, Ct: máxima, mínima e fechamento da barra.
- Vt: volume negociado.
- Nt: número de negócios, via Trades(), se validado.
- Ft: volume financeiro, via FinancialVol(False, False), se validado.
- Wt: VWAP diária, via VWAP(1), se validada.
- t0: abertura da sessão operacional.

Todos os acumuladores, médias, baselines e estados reiniciam em t0. Na V1, níveis automáticos são formados no próprio dia.

## 2. Sweep superior

Eup(t) = (Ht - R) / τ

Há candidato de sweep superior quando Ht > R e Eup(t) >= θ_sweep. É uma hipótese de reversão vendedora, não confirmação.

## 3. Sweep inferior

Edown(t) = (R - Lt) / τ

Há candidato de sweep inferior quando Lt < R e Edown(t) >= θ_sweep. É uma hipótese de reversão compradora, não confirmação.

θ_sweep é configurável em ticks; ainda não foi calibrado.

## 4. Excursão e duração

Armazenar referência, extremo, excursão máxima em ticks, primeira violação, tempo até o extremo e barras desde o evento. O evento não pode atualizar extremos com dados anteriores à sua criação.

## 5. Reclaim

Após sweep superior, reclaim ocorre quando Ct < R. Após sweep inferior, reclaim ocorre quando Ct > R. O fechamento é a regra conservadora de barra. Reclaim precisa ocorrer dentro de W_reclaim. Não presumir sequência intrabar quando apenas OHLC estiver disponível.

## 6. Acceptance

Acceptance é permanência além do nível por K fechamentos consecutivos ou regra temporal equivalente. Sweep superior: fechamentos acima de R; sweep inferior: fechamentos abaixo de R. K e janela serão calibrados posteriormente.

## 7. Volume relativo intrassessão

RVOL(t) = Vt / BaselineVolume_same_time_today

O baseline usa apenas observações anteriores do dia corrente em horário comparável. Se não houver amostra suficiente, retornar BASELINE_NOT_READY; nunca preencher com dados do dia anterior.

## 8. Volume financeiro

Ft é o valor fornecido por FinancialVol(False, False), sujeito à validação contra o indicador nativo e à semântica de exclusão/inclusão de leilões e trades diretos. O parâmetro SoAgressores depende do opcional Plugin Tape Reading. Volume financeiro mede atividade econômica negociada; não identifica sozinho o lado agressor nem prova absorção.

## 9. Resposta do preço ao volume

PE(t) = (abs(Ct - C(t-1)) / τ) / max(Vt, ε)

Baixa eficiência de deslocamento com volume alto pode ser evidência candidata para investigação. Sem dados de agressor e sequência do livro, não chamar isso de absorção comprovada.

## 10. VWAP

VWAP(1) é documentada como VWAP diária. Deve ser comparada com a VWAP nativa no gráfico e com a sessão operacional. Se a função não reiniciar no horário desejado ou não corresponder à sessão definida, a V1 deverá calcular/ancorar a VWAP por método compatível e validado, ou marcar a variável indisponível.

## 11. Delta e OFI — extensões

Se uma versão Pro disponibilizar dados confiáveis de agressão:

Delta(t) = AggBuy(t) - AggSell(t)

CVD(t) = soma de Delta desde t0

CVD reinicia em t0. OFI requer alterações sequenciais de melhor bid/ask e quantidades; snapshot isolado não basta.

## 12. Confirmação estrutural

Após reclaim, observar W_confirm para quebra de microestrutura oposta à excursão. A referência estrutural precisa estar confirmada antes de ser usada; não usar pivô futuro retrospectivamente.

## 13. Ambiguidade intrabar

Com OHLC, não se sabe necessariamente se máxima ou mínima ocorreu primeiro. Se uma barra atravessar a referência e também fechar do lado oposto, marcar sequência intrabar desconhecida; não inventar ordem de negócios.

## 14. Máquina de estados

IDLE -> LEVEL_ARMED -> SWEEP_CANDIDATE -> RECLAIM_OBSERVED ou ACCEPTANCE_OUTSIDE -> CONFIRMATION_PENDING -> REVERSAL_CONFIRMED ou BREAKOUT_CONTINUATION -> INVALIDATED ou EXPIRED

Reinício da sessão limpa estados transitórios do dia anterior.

## 15. Parâmetros pendentes

- θ_sweep;
- W_reclaim;
- K_acceptance;
- W_acceptance;
- W_confirm;
- regra de microestrutura;
- baseline mínimo intrassessão;
- política para barra ambígua;
- horário exato de abertura operacional WINFUT.

Nenhum valor será escolhido com base no conjunto final de teste.
