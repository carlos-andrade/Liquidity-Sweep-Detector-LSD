# Auditoria Semântica de Dados — Manual NTSL 4.4

**Projeto:** Liquidity Sweep Detector (LSD)  
**Alvo:** Profit One 5.0.4.43  
**Data:** 2026-12-06  
**Estado:** correção documental; testes Quantity/QuantityVol pendentes

## 1. Correção crítica

A leitura literal do Manual NTSL 4.4 exige separar os campos abaixo. O termo genérico "volume" não pode ser usado como sinônimo de contratos.

| Símbolo NTSL | Definição no manual | Semântica LSD |
|---|---|---|
| `Volume` | Volume financeiro de cada candle (seção 4.2, p. 5) | Série de volume financeiro fornecida pela plataforma |
| `Quantity` | Contratos negociados de cada candle (seção 4.2, p. 5) | Quantidade de contratos da barra |
| `FinancialVol(False, False)` | Indicador Volume Financeiro (seção 20.53, p. 306) | Volume financeiro com opções de volume projetado e leilão/trades diretos |
| `QuantityVol(False, False)` | Indicador Volume Quantidade (seção 20.102, p. 372) | Quantidade negociada com opções equivalentes |
| `Trades()` | Número de negócios (seção 20.147) | Contagem de negócios por barra |

## 2. Consequência para o projeto

1. `Volume` e `FinancialVol` não são métricas independentes de natureza diferente: ambas representam volume financeiro, embora a função FinancialVol permita controlar opções explicitamente.
2. `Quantity` e `QuantityVol` representam quantidade negociada; QuantityVol também expõe as opções de cálculo.
3. `Trades()` mede número de negócios, não contratos.
4. Nenhuma dessas grandezas, isoladamente, identifica o lado agressor.
5. O núcleo não deve usar o nome genérico "volume" em variáveis internas. Usar nomes semânticos: `FinancialVolume`, `ContractQuantity` e `TradeCount`.

## 3. Impacto sobre os testes anteriores

- P1-002 (`Volume`) comprova compilação e plot da série financeira documentada na seção 4.2.
- P1-004 (`FinancialVol(False, False)`) comprova compilação e plot da função de volume financeiro com parâmetros explícitos.
- Os dois testes não devem ser contados como duas classes distintas de atividade de mercado.
- A equivalência numérica entre Volume e FinancialVol ainda precisa ser medida; diferenças podem decorrer das opções de inclusão/exclusão e da implementação do indicador.
- A dimensão de quantidade negociada ainda não foi testada no Profit One; foram criados P1-006 (`Quantity`) e P1-007 (`QuantityVol(False, False)`).

## 4. Regra de VWAP

O Manual NTSL 4.4 define VWAP como preço médio ponderado pelo volume e documenta `VWAP(1)` como periodicidade diária (seção 20.151, p. 435). O manual não especifica nessa seção o horário de início operacional intradiário nem comprova que o acumulador diário exclui pré-abertura.

A VWAP própria do LSD não será codificada até validar a fonte de peso quantitativo no Profit One e o comportamento da barra que atravessa a abertura.

## 5. Regra temporal e gráficos atemporais

O Manual NTSL 4.4 define `Time()` como hora de abertura do candle (seção 16.55, p. 166), `TimeExchange()` como horário do candle no timezone da bolsa (seção 16.56, p. 167), e `Date()` como data do candle (seção 16.15, p. 119). Para o perfil WINFUT com regra de 09:00 BRT, o gate deve usar `TimeExchange()` e a data do candle, não o relógio local do computador.

Para o escopo deste projeto, a sessão regular do WINFUT na B3 começa às 09:00 BRT. Não presumir que o gráfico 60000T forma uma barra iniciada antes das 09:00 e concluída depois da abertura. Essa hipótese depende do comportamento real do Profit na transição entre sessões e ainda não foi observada nas evidências do projeto.

A regra do LSD é objetiva: iniciar a sessão lógica na abertura regular às 09:00 BRT, usando `TimeExchange()` e a data do candle. Só tratar uma barra como atravessando a fronteira se isso for efetivamente observado no Profit One 5.0.4.43; não introduzir descarte de barra ou estado ambíguo por hipótese. O teste P1-008 confirma compilação e plot ativo nas barras visíveis, mas a transição 0→1 ainda requer histórico que mostre candles anteriores às 09:00.

## 6. Fontes

Manual NTSL Versão 4.4, 03/08/2026:
- Seção 4.2, p. 5 — Quantity e Volume.
- Seção 16.15, p. 119 — Date().
- Seção 16.55, p. 166 — Time().
- Seção 20.53, p. 306 — FinancialVol().
- Seção 20.102, p. 372 — QuantityVol().
- Seção 20.147 — Trades().
- Seção 20.151, p. 435 — VWAP().
