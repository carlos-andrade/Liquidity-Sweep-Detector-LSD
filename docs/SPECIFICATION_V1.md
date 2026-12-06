# Especificação Funcional V1 — Liquidity Sweep Detector

**Versão:** V1.1-DRAFT  
**Data:** 2026-12-06  
**Plataforma mínima:** Profit One  
**Estado:** especificação em revisão; implementação ainda não iniciada

## 1. Finalidade

Detectar varreduras de referências intraday e classificar separadamente a resposta posterior do preço: reclaim, aceitação, continuação, reversão confirmada, invalidação ou expiração.

## 2. Plataformas e compatibilidade

- Profit One é requisito mínimo obrigatório.
- Profit Pro e Ultra são plataformas adicionais.
- Núcleo V1 deve compilar e funcionar no Profit One.
- Nenhuma função exclusiva de Pro, Ultra, Scalper ou Automação Premium pode ser dependência do núcleo.
- Recursos adicionais serão ativados apenas em módulos opcionais após teste por versão/licença.

## 3. Escopo inicial

- Ativo de pesquisa: WINFUT.
- Ambiente: intraday / Day Trade.
- Linguagem-alvo: NTSL, subconjunto compatível com Profit One.
- V1: indicador/detector; sem envio automático de ordens.
- Fonte de dados primária: dados efetivamente disponíveis no Profit One.

## 4. Regra de sessão

Todos os acumuladores, médias, estatísticas, estados transitórios e janelas do núcleo devem iniciar na abertura da sessão operacional do dia e ser reiniciados no início da sessão seguinte.

Não misturar estatísticas do dia anterior com o dia atual. Na V1, níveis de sessões anteriores também ficam desativados como referências automáticas, salvo decisão expressa posterior. A abertura da sessão define o ponto zero dos cálculos diários.

## 5. Requisitos funcionais

### RF-001 — Mapeamento intraday

Identificar referências formadas no próprio dia, conhecidas no instante de uso: abertura, máximas/mínimas intraday já observadas e pivôs somente após confirmação.

### RF-002 — Detecção de violação

Detectar excursão além da referência por limiar em ticks, usando dados disponíveis no Profit One. A detecção não depende de retorno.

### RF-003 — Registro de sweep

Registrar direção, nível, extremo, excursão, horário e qualidade dos dados.

### RF-004 — Reclaim

Detectar retorno para o lado anterior da referência dentro de janela configurável.

### RF-005 — Acceptance

Detectar permanência além do nível segundo regra explícita de fechamento e/ou duração. Não classificar aceitação com base em uma única violação isolada.

### RF-006 — Volume e resposta do preço

Medir volume, número de negócios se disponível e deslocamento. Volume não pode ser rotulado como agressão ou absorção.

### RF-007 — VWAP

Usar VWAP intraday somente se confirmada no Profit One. Reiniciar na abertura da sessão operacional. Se indisponível, a função VWAP do classificador deve ser marcada como indisponível, sem impedir o núcleo.

### RF-008 — Extensões de fluxo

Delta/agressão será módulo opcional para versões que disponibilizem as funções. Não é requisito da V1-One.

### RF-009 — L1

Bid/Ask, tamanho e spread podem ser extensão opcional após validação. Snapshot estático não pode ser chamado de OFI.

### RF-010 — Confirmação estrutural

A reversão exige critérios posteriores ao sweep, dentro de janela limitada e sem look-ahead.

### RF-011 — Expiração/invalidação

Eventos sem confirmação expiram; aceitação além do nível pode invalidar a hipótese de reversão.

### RF-012 — Auditabilidade

Cada classificação deve expor evidências, dados disponíveis, versão, parâmetros e motivo.

## 6. Estados e classificações

| Código | Significado |
|---|---|
| `SWEEP_UPPER_CANDIDATE` | Excursão acima de referência intraday |
| `SWEEP_LOWER_CANDIDATE` | Excursão abaixo de referência intraday |
| `RECLAIM_OBSERVED` | Preço voltou ao lado anterior |
| `ACCEPTANCE_OUTSIDE` | Critério de permanência além do nível satisfeito |
| `REVERSAL_CONFIRMED_BULLISH` | Sweep inferior seguido de confirmação compradora |
| `REVERSAL_CONFIRMED_BEARISH` | Sweep superior seguido de confirmação vendedora |
| `BREAKOUT_CONTINUATION` | Aceitação/continuação além da referência |
| `NO_CONFIRMATION` | Evidência insuficiente |
| `INVALIDATED` | Hipótese invalidada |
| `EXPIRED` | Janela de confirmação terminou |

## 7. Requisitos não funcionais

- Compilar no Profit One.
- Determinismo para os mesmos dados e parâmetros.
- Sem look-ahead ou repainting.
- Reinício diário de todos os estados e acumuladores.
- Degradação controlada quando VWAP, Trades, L1 ou Delta estiverem indisponíveis.
- Sem score opaco: expor as condições individuais.
- Respeitar tick size e especificação do contrato.

## 8. Critérios de aceitação

1. Compila no Profit One sem funções de Pro/Ultra/Scalper.
2. Executa no Profit One em gráfico intraday WINFUT.
3. Todos os acumuladores e referências V1 partem da abertura da sessão.
4. Não usa dados do dia anterior em cálculos ou níveis automáticos.
5. Sweep pode ser registrado sem reclaim.
6. Reclaim e acceptance são estados separados.
7. Casos OHLC ambíguos são identificados, sem inventar sequência intrabar.
8. Replay e testes históricos não utilizam informação futura.
9. Funções opcionais ausentes não impedem o núcleo.

## 9. Fora do escopo

- Automação de ordens.
- Promessa de rentabilidade.
- Detecção de intenção/manipulação.
- Dependência de Cumulative Delta/OFI/L2.
- Uso do VIX como gatilho.
- Generalização automática para WDO, ações ou criptoativos.

## 10. Próxima etapa

Fechar o modelo matemático e construir testes unitários/visuais com dados OHLCV do próprio dia, antes de codificar a primeira versão NTSL.
