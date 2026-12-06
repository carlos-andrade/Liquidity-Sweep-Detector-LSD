# Arquitetura Técnica — Liquidity Sweep Detector

**Versão:** 0.1.0  
**Estado:** proposta arquitetural inicial  
**Data:** 2026-12-06

## 1. Objetivo arquitetural

Transformar a hipótese informal de caça-stop em uma cadeia auditável de eventos e evidências. O sistema não tentará descobrir ordens stop individuais ocultas; identificará padrões observáveis compatíveis com varredura de liquidez.

## 2. Pipeline lógico

```text
Dados de mercado
    |
    v
Normalização e contexto da sessão
    |
    v
Liquidity Mapping
    |
    v
Sweep Detection
    |
    +------> evento ausente ------> NO_EVENT
    |
    v
Volume / Delta / Price Response
    |
    v
Absorption Evidence
    |
    v
Post-Sweep Structure
    |
    +------> aceitação além do nível -> BREAKOUT_CONTINUATION
    |
    +------> dados insuficientes ------> NO_CONFIRMATION
    |
    +------> falha da hipótese --------> INVALIDATED
    |
    v
Classificação e registro do evento
```

## 3. Camadas

### 3.1 Data & Session Layer

Responsabilidades:
- receber candles, negócios, volume e, quando disponível, agressão;
- aplicar validação de timestamp, sequência e integridade;
- segmentar sessões e dias de negociação;
- manter unidades e convenções explícitas;
- evitar mistura de estatísticas entre sessões quando o parâmetro exigir reinício diário.

A origem dos dados e a granularidade disponível serão documentadas por plataforma e ativo.

### 3.2 Liquidity Mapping

Referências candidatas:
- máxima e mínima da sessão corrente;
- máxima e mínima da sessão anterior;
- pivôs confirmados;
- máximas/mínimas iguais dentro de tolerância parametrizada;
- abertura da sessão;
- níveis redondos, somente se configurados e justificados.

Cada referência deve ter: identificador, preço, tipo, horário de criação, sessão de origem, estado e regra de expiração.

### 3.3 Sweep Detection

Um evento candidato requer:
- referência válida previamente registrada;
- preço negociado além da referência por excursão mínima configurável;
- medição da excursão em ticks e/ou volatilidade local;
- janela de observação limitada;
- classificação separada entre simples violação, retorno ao nível e aceitação além do nível.

O retorno não deve ser exigido para registrar a **varredura candidata**; ele pertence à avaliação posterior. Isso evita definição circular.

### 3.4 Volume & Price Response

Métricas candidatas:
- volume total durante a excursão;
- volume financeiro, quando calculável e disponível;
- deslocamento líquido e excursão adversa/favorável;
- volume por unidade de deslocamento;
- comparação com distribuição histórica condicionada por horário e regime.

Não assumir que volume elevado, sozinho, indica absorção.

### 3.5 Delta & Absorption

Quando dados confiáveis de agressão estiverem disponíveis:
- delta = volume agressor comprador − volume agressor vendedor, segundo convenção da fonte;
- avaliar delta acumulado em janela consistente;
- comparar agressão com resposta do preço;
- procurar agressão intensa sem progressão proporcional;
- confirmar se o comportamento não é explicado por baixa liquidez, mudança de regime ou erro de classificação.

**Limitação:** a qualidade do Cumulative Delta depende da classificação de agressor e da granularidade do feed. Dados aproximados devem ser identificados como tais.

### 3.6 VWAP Context

A VWAP é variável contextual:
- distância do preço à VWAP;
- inclinação/variação da VWAP;
- recuperação ou rejeição após o evento;
- posição do preço em relação à VWAP.

A especificação de reinício da VWAP deve ser explícita por sessão. Não misturar sessões por acidente.

### 3.7 Volatility Context

O VIX pode ser usado como indicador externo de regime de volatilidade/aversão ao risco, com timestamp e defasagem respeitados. Não representa a volatilidade implícita do WINFUT nem confirma diretamente absorção neste contrato.

Priorizar também medidas locais calculadas a partir do próprio ativo, como range, volatilidade realizada e distribuição de excursões.

### 3.8 Confirmation Engine

Avalia evidências independentes:
- retorno para dentro da faixa anterior;
- fechamento/negociação sustentada do lado recuperado;
- mudança de estrutura de curto prazo;
- resposta de volume e delta;
- contexto VWAP;
- invalidação por aceitação sustentada além da referência.

A confirmação poderá ser graduada; não reduzir o evento a uma pontuação opaca sem expor as evidências.

## 4. Máquina de estados conceitual

```text
IDLE
  -> LEVEL_ARMED
  -> SWEEP_CANDIDATE
  -> RECLAIM_OBSERVED (ou ACCEPTANCE_OUTSIDE)
  -> CONFIRMATION_PENDING
  -> CONFIRMED_BULLISH / CONFIRMED_BEARISH
  -> INVALIDATED / EXPIRED
```

As transições precisam ser mutuamente compreensíveis, temporalmente ordenadas e reproduzíveis. Um evento expirado não pode ser confirmado posteriormente sem regra explícita.

## 5. Contrato de saída

Cada evento deve registrar, no mínimo:
- event_id;
- ativo e sessão;
- timestamp e timeframe/base de dados;
- referência violada e seu tipo;
- direção da varredura;
- preço da referência, extremo e excursão;
- volume e delta, com origem/qualidade;
- estado de retorno/aceitação;
- contexto VWAP e volatilidade;
- estado final, razões e timestamp da decisão;
- parâmetros e versão do algoritmo.

## 6. Separação entre pesquisa e execução

A V1 é detector/classificador e instrumento de observação. Envio de ordens, sizing, stops operacionais e gestão de posição ficam fora do escopo inicial. Só poderão ser considerados após evidência estatística, simulação de custos e especificação de risco separada.

## 7. Decisões pendentes

- Feed e fonte oficial de negócios/volume/agressão.
- Granularidade mínima disponível no Profit One/Pro.
- Definição objetiva de pivô e igualdade de máximas/mínimas.
- Tolerâncias por ativo e regime.
- Janela máxima entre sweep e reclaim.
- Métricas e limiares calibrados sem look-ahead.
- Estratégia de backtest e validação walk-forward.
