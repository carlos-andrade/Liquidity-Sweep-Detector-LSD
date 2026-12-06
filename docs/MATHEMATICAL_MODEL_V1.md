# Modelo Matemático V1 — Liquidity Sweep Detector

**Versão:** 0.1.0-DRAFT  
**Data:** 2026-12-06  
**Plataforma mínima:** Profit One  
**Ativo de referência:** WINFUT  
**Unidade de preço:** ticks do contrato

Este documento define variáveis e relações iniciais. Não fixa limiares numéricos: estes deverão ser calibrados apenas em amostra de desenvolvimento e validados fora da amostra.

## 1. Convenções

- (\tau): tamanho mínimo do tick do contrato.
- (R): preço da referência intraday.
- (H_t,L_t,C_t): máxima, mínima e fechamento da barra (t).
- (V_t): volume negociado na barra.
- (N_t): número de negócios, se disponível.
- (t_0): abertura da sessão operacional.
- Todos os estados, acumuladores, médias e janelas reiniciam em (t_0).

Na V1, referências são criadas no próprio dia e só podem ser usadas depois de conhecidas. Não carregar níveis automáticos do dia anterior.

## 2. Direção do sweep

### Sweep superior

Uma referência (R) é varrida para cima quando:

[
E^{up}_t = \frac{H_t-R}{\tau}
]

e (E^{up}_t \geq \theta_{sweep}), com (H_t>R).

O evento é um candidato de reversão vendedora, não uma confirmação.

### Sweep inferior

[
E^{down}_t = \frac{R-L_t}{\tau}
]

e (E^{down}_t \geq \theta_{sweep}), com (L_t<R).

O evento é um candidato de reversão compradora, não uma confirmação.

(\theta_{sweep}) é parâmetro configurável em ticks. O valor não está definido nesta fase.

## 3. Excursão máxima

Para cada evento, armazenar:
- nível (R);
- extremo máximo/mínimo alcançado;
- excursão máxima em ticks;
- número de barras desde a violação;
- horário da primeira violação;
- horário do extremo observado.

Não atualizar o extremo usando barras anteriores à criação do evento.

## 4. Reclaim

Após sweep superior, reclaim ocorre quando o preço retorna e fecha do lado inferior da referência, conforme regra configurável.

[
Reclaim^{up}_t = (C_t < R)
]

Após sweep inferior:

[
Reclaim^{down}_t = (C_t > R)
]

O fechamento é usado como regra conservadora de barra. Uma regra intrabar exigiria dados e sequência que o núcleo OHLC pode não fornecer.

Reclaim deve ocorrer dentro de (W_{reclaim}) barras após a violação. Se a janela terminar sem retorno, o evento não é automaticamente uma reversão.

## 5. Acceptance

Acceptance é uma classificação separada de reclaim. Definir por permanência além do nível durante (K) fechamentos consecutivos ou por uma regra temporal equivalente:

- acima de (R), para sweep superior;
- abaixo de (R), para sweep inferior.

(K) e a janela de aceitação são parâmetros ainda não calibrados. Um evento pode permanecer sem confirmação se nenhum critério for satisfeito.

## 6. Volume relativo intrassessão

O volume da barra/evento pode ser comparado apenas com observações anteriores do mesmo dia:

[
RVOL_t = \frac{V_t}{BaselineVolume_{same\_time,\;today}}
]

A baseline deve ser construída sem incluir a própria observação futura e sem importar dias anteriores. Se a amostra intraday ainda for insuficiente, retornar estado `BASELINE_NOT_READY`; não preencher com dados de ontem.

O baseline pode usar mediana de barras anteriores comparáveis do mesmo dia, desde que haja quantidade mínima de observações.

## 7. Eficiência de deslocamento

Uma medida exploratória de deslocamento por volume:

[
PE_t = \frac{|C_t-C_{t-1}|/\tau}{\max(V_t,\epsilon)}
]

Esta razão não é uma medida direta de absorção. Valores baixos com volume alto podem motivar investigação, mas não provam liquidez passiva absorvendo agressão, especialmente sem dados de agressor.

## 8. Trade Delta e OFI — módulos não obrigatórios

Se uma versão Pro disponibilizar dados confiáveis de agressão:

[
\Delta_t = AggBuy_t - AggSell_t
]

[
CVD_t = \sum_{i=t_0}^{t}\Delta_i
]

O CVD reinicia em (t_0). Não misturar sessões.

OFI requer alterações sequenciais de melhor bid/ask e quantidades. Não calcular OFI a partir de uma fotografia isolada. A fórmula e o tratamento de eventos devem ser definidos em documento próprio, após confirmar que a plataforma entrega a sequência necessária.

## 9. VWAP

Se VWAP diária estiver disponível e validada no Profit One:

[
VWAP_t = \frac{\sum_{i=t_0}^{t} P_i V_i}{\sum_{i=t_0}^{t} V_i}
]

A VWAP deve iniciar na sessão atual. A fonte pode fornecer cálculo nativo; se for utilizada função nativa, comparar o resultado com a definição e confirmar o reset. Não assumir equivalência sem teste.

## 10. Confirmação estrutural

Depois do reclaim, observar uma janela (W_{confirm}) para quebra de microestrutura oposta à excursão:

- sweep inferior: confirmação compradora requer superar uma referência estrutural formada depois do evento;
- sweep superior: confirmação vendedora requer perder uma referência estrutural formada depois do evento.

A referência estrutural deve estar confirmada antes de ser usada. Não usar pivô futuro retrospectivamente.

## 11. Ambiguidade intrabar

Com apenas OHLC, não se sabe necessariamente se a máxima ou mínima ocorreu primeiro dentro da barra. Se uma mesma barra atravessar o nível e também fechar do lado oposto, registrar a ambiguidade e não inventar a sequência dos negócios.

O motor de estados deve distinguir:
- evento observável com sequência conhecida;
- evento detectado apenas por OHLC, com sequência intrabar desconhecida.

## 12. Máquina de estados

```text
IDLE
  -> LEVEL_ARMED
  -> SWEEP_CANDIDATE
  -> RECLAIM_OBSERVED | ACCEPTANCE_OUTSIDE
  -> CONFIRMATION_PENDING
  -> REVERSAL_CONFIRMED | BREAKOUT_CONTINUATION
  -> INVALIDATED | EXPIRED
```

As transições devem ser monotônicas no tempo. Reinício de sessão limpa estados transitórios do dia anterior.

## 13. Parâmetros ainda em aberto

- theta_sweep (ticks);
- W_reclaim;
- K_acceptance;
- W_acceptance;
- W_confirm;
- regra de microestrutura;
- baseline mínimo de volume;
- política para barra ambígua;
- definição exata da sessão WINFUT e tratamento de leilões.

Nenhum valor deve ser escolhido com base em otimização sobre o conjunto final de teste.
