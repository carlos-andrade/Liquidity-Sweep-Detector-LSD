# Especificação Funcional V1 — Liquidity Sweep Detector

**Versão:** V1.0-DRAFT  
**Data:** 2026-12-06  
**Estado:** rascunho aprovado para investigação, não implementação final

## 1. Finalidade

Detectar eventos de varredura de liquidez em contexto intraday e classificar, de forma separada, se existem evidências posteriores compatíveis com reversão ou continuação.

## 2. Ambiente e ativo prioritário

- Ambiente: combinado (varredura + evidência de absorção + confirmação pós-evento).
- Mercado inicial de estudo: WINFUT.
- Outros ativos da B3 somente após parametrização e validação próprias.
- Plataforma de implementação a avaliar: Profit/Nelogica (NTSL), sem assumir antecipadamente que todos os dados necessários estão acessíveis.

## 3. Requisitos funcionais

### RF-001 — Mapeamento de níveis

O sistema deve registrar referências de liquidez candidatas com origem, preço, horário, sessão e validade.

### RF-002 — Detecção de violação

O sistema deve identificar negociação além de uma referência por excursão mínima parametrizável, medida em ticks e/ou unidade de volatilidade.

### RF-003 — Registro de sweep

A ocorrência candidata deve ser registrada mesmo antes de existir retorno ao nível. A detecção do evento não pode depender da confirmação da reversão.

### RF-004 — Reclaim e aceitação

O sistema deve distinguir:
- retorno para dentro da região anterior (*reclaim*);
- permanência/aceitação além do nível;
- ausência de evidência suficiente.

### RF-005 — Volume e resposta do preço

O sistema deve medir volume e deslocamento na janela do evento e comparar com uma referência estatística apropriada.

### RF-006 — Delta e absorção

Quando dados de agressão confiáveis existirem, o sistema deve avaliar desequilíbrio agressor e resposta do preço. A ausência desses dados deve degradar explicitamente a confiança, nunca ser substituída silenciosamente por estimativa não identificada.

### RF-007 — VWAP

O sistema deve fornecer contexto de preço em relação à VWAP. Regra de sessão e reinício precisam ser explícitos.

### RF-008 — Volatilidade

O sistema deve admitir contexto de volatilidade local e variável externa VIX, mantendo timestamps e fonte. O VIX não poderá ser usado como prova isolada do evento.

### RF-009 — Confirmação estrutural

A hipótese de reversão só pode avançar após critérios de confirmação definidos e testados. O sistema deve também permitir classificação de continuação.

### RF-010 — Expiração e invalidação

Todo evento candidato deve expirar após janela definida ou ser invalidado por critérios objetivos.

### RF-011 — Auditabilidade

Cada classificação deve expor os dados, parâmetros e razões que a produziram.

## 4. Classificações

| Código | Significado |
|---|---|
| `SWEEP_BULLISH_CANDIDATE` | Varredura abaixo de referência; hipótese de reversão compradora ainda não confirmada |
| `SWEEP_BEARISH_CANDIDATE` | Varredura acima de referência; hipótese de reversão vendedora ainda não confirmada |
| `BREAKOUT_CONTINUATION` | Evidência de aceitação e continuação além da referência |
| `REVERSAL_CONFIRMED_BULLISH` | Critérios de confirmação compradora atendidos |
| `REVERSAL_CONFIRMED_BEARISH` | Critérios de confirmação vendedora atendidos |
| `NO_CONFIRMATION` | Evento observado, mas evidência insuficiente |
| `INVALIDATED` | Hipótese invalidada por regra objetiva |
| `EXPIRED` | Janela de confirmação terminou |

## 5. Requisitos não funcionais

- Determinismo: mesmos dados e parâmetros devem produzir os mesmos eventos.
- Sem look-ahead: nenhuma informação futura pode influenciar decisão anterior.
- Rastreabilidade: cada evento deve registrar versão e parâmetros.
- Robustez: lidar com dados ausentes, atrasados, duplicados e sessões descontínuas.
- Desempenho: adequado à atualização intraday, a definir após conhecer a plataforma.
- Transparência: evidências individuais devem ser visíveis; não esconder tudo em score composto.

## 6. Critérios de aceitação documental

- Definições operacionais de sweep, reclaim, aceitação e invalidação.
- Estados temporais sem ambiguidade.
- Separação entre detecção e confirmação.
- Fonte e qualidade dos dados explicitadas.
- Plano de teste sem look-ahead e com custos realistas.
- Parâmetros iniciais identificados como hipóteses, não como valores otimizados.

## 7. Fora do escopo da V1

- Execução automática de ordens.
- Promessa de taxa de acerto ou rentabilidade.
- Detecção de intenção/manipulação de participantes.
- Uso de VIX como gatilho de entrada.
- Generalização automática de WINFUT para WDOFUT, ações ou criptoativos.

## 8. Próxima etapa

Concluir pesquisa de microestrutura, fontes de dados e definições de eventos; em seguida, produzir protocolo quantitativo de validação antes de codificar o indicador.
