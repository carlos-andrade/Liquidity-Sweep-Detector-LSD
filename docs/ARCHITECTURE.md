# Arquitetura Técnica — Liquidity Sweep Detector

**Versão:** 0.2.0  
**Estado:** arquitetura revisada  
**Data:** 2026-12-06

## 1. Requisito de plataforma

A plataforma mínima obrigatória é **Profit One**. Profit Pro e Profit Ultra são extensões progressivas, nunca pré-requisitos para compilar e executar o núcleo.

A arquitetura deve ser dividida em:
- núcleo universal Profit One;
- módulos opcionais ativados apenas quando a função, produto, licença e feed forem comprovados;
- uma camada de capacidades que indique quais evidências estão realmente disponíveis.

Nenhuma função exclusiva do Pro, Ultra ou Scalper pode ser chamada incondicionalmente pelo núcleo.

## 2. Pipeline lógico

```text
Dados compatíveis com Profit One
    |
    v
Validação / normalização / sessão
    |
    v
Liquidity Mapping
    |
    v
Sweep Detection
    |
    v
Price + Volume + Trades Response
    |
    +----> retorno insuficiente -> NO_CONFIRMATION
    |
    v
Reclaim / Acceptance
    |
    v
Confirmação estrutural
    |
    +----> aceitação além do nível -> BREAKOUT_CONTINUATION
    +----> reversão confirmada ----> REVERSAL_CONFIRMED
    +----> janela encerrada --------> EXPIRED

Módulos opcionais (não bloqueantes):
    L1 Book -> OFI L1 experimental
    Pro Delta -> agressão / Trade Delta / Cumulative Delta
    Ultra -> VolumeAtPrice e extensões
```

## 3. Camada de dados mínima — LSD-CORE

A V1-One deve conseguir operar com:
- timestamp/índice de barra e sessão;
- OHLC;
- volume negociado;
- número de negócios, se a função estiver disponível no produto;
- tick size do ativo;
- referências de máximas/mínimas calculadas sem look-ahead.

VWAP, Trades e funções L1 serão habilitadas no núcleo somente após compilação e teste na versão Profit One utilizada. Se uma função não estiver disponível, o núcleo deve possuir alternativa baseada em dados básicos, sem simular uma variável que não existe.

## 4. Camada L1 opcional

O manual NTSL 4.4 lista AskPrice, AskSize, BidPrice, BidSize e BookSpread como funções de disponibilidade ampla. Isso é evidência documental, não prova de atualização confiável em todos os contextos One.

Após teste, a camada poderá:
- medir spread;
- medir desequilíbrio estático de tamanho no topo;
- coletar snapshots sequenciais, se a estratégia receber atualizações suficientes.

Uma fotografia estática de bid/ask não é OFI. OFI L1 exige sequência temporal de mudanças de preço/tamanho e tratamento de eventos. Se NTSL não expuser a sequência com granularidade suficiente, não declarar OFI no indicador.

## 5. Camada Delta opcional

O manual NTSL 4.4 identifica funções como AgressionVolBuy, AgressionVolSell e AccAgressSaldo como disponíveis em Pro/Ultra ou módulo Scalper, não como requisito universal Profit One.

Consequências:
- não referenciar essas funções no código-base One;
- manter Delta como extensão compilada separadamente ou ativada por perfil de produto, se a arquitetura NTSL permitir;
- não exigir o módulo Scalper;
- verificar unidade, janela, reset, atualização e equivalência antes de usar.

## 6. Camada Ultra opcional

VolumeAtPrice e funcionalidades dependentes de Ultra/Automação Premium ficam fora do núcleo e não serão necessárias para V1-One.

## 7. Liquidity Mapping

Referências possíveis:
- máxima/mínima da sessão corrente, usando somente informação já observada;
- máxima/mínima da sessão anterior;
- pivôs confirmados apenas após confirmação temporal;
- extremos iguais com tolerância em ticks;
- abertura da sessão;
- níveis redondos, quando configurados.

Cada nível contém preço, tipo, origem, timestamp, sessão, regra de validade e estado.

## 8. Sweep Detection

O evento candidato requer:
- referência conhecida antes do evento;
- negociação/observação além da referência por excursão mínima;
- excursão expressa em ticks;
- janela de observação limitada;
- registro do extremo e do tempo até o extremo.

O retorno para dentro do nível não é requisito de detecção. É evento posterior (reclaim).

## 9. Resposta de preço e volume

No núcleo One, medir:
- volume da barra/evento;
- negócios, se suportado;
- deslocamento do preço;
- excursão e eficiência de deslocamento;
- comparação com baseline histórico condicionado por horário/sessão.

Não inferir agressão, absorção passiva ou intenção a partir de volume total isolado.

## 10. Confirmação

Estados posteriores:
- RECLAIM_OBSERVED;
- ACCEPTANCE_OUTSIDE;
- CONFIRMATION_PENDING;
- REVERSAL_CONFIRMED;
- BREAKOUT_CONTINUATION;
- INVALIDATED;
- EXPIRED.

Critérios quantitativos serão fixados em MATHEMATICAL_MODEL_V1 e validados sem look-ahead.

## 11. Máquina de estados

```text
IDLE
 -> LEVEL_ARMED
 -> SWEEP_CANDIDATE
 -> RECLAIM_OBSERVED | ACCEPTANCE_OUTSIDE
 -> CONFIRMATION_PENDING
 -> REVERSAL_CONFIRMED | BREAKOUT_CONTINUATION
 -> INVALIDATED | EXPIRED
```

## 12. Contrato de saída

Cada evento deve registrar:
- event_id, ativo, sessão, timeframe;
- referência e origem;
- preço de referência, extremo e excursão em ticks;
- timestamps de violação, reclaim e confirmação;
- volume, negócios e variáveis opcionais;
- data_quality_tier e capabilities presentes;
- estado final, razões, versão e parâmetros.

## 13. Separação pesquisa/execução

V1 é indicador/detector e classificador. Não envia ordens. Gestão de posição, sizing e automação ficam fora do escopo até validação independente.
