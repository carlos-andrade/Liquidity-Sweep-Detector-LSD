# Registro de Implementação — LSD V1

**Data:** 2026-12-06  
**Alvo:** Profit One 5.0.4.43 (licença Cliente)  
**Branch:** main  
**Marco:** M0 — Smoke tests de compatibilidade NTSL  
**Estado:** nove smoke tests compilados pelo usuário; P1-009 NEW_DAY compilado e com pulso visual de mudança de data; validação comparativa das séries e teste de fronteira de sessão ainda pendentes

## 1. Objetivo do marco

Validar de forma isolada as séries e funções que poderão compor o núcleo LSD-CORE-ONE, evitando integração prematura de dependências incompatíveis com o Profit One.

## 2. Fontes criadas

- `src/ntsl/tests/LSD_P1_001_OHLC.src`
- `src/ntsl/tests/LSD_P1_002_VOLUME.src`
- `src/ntsl/tests/LSD_P1_003_TRADES.src`
- `src/ntsl/tests/LSD_P1_004_FINANCIALVOL.src`
- `src/ntsl/tests/LSD_P1_005_VWAP_DAILY.src`
- `src/ntsl/tests/LSD_P1_006_QUANTITY.src`
- `src/ntsl/tests/LSD_P1_007_QUANTITYVOL.src`
- `src/ntsl/tests/LSD_P1_008_SESSION_GATE.src`
- `src/ntsl/tests/LSD_P1_009_NEW_DAY.src`

Os scripts são indicadores passivos, sem envio de ordens, sem PRINT e sem ConsoleLog.

## 3. Base documental

Os protótipos foram escritos a partir do Manual NTSL 4.4 fornecido no projeto:
- Estrutura de indicador e instrução Plot: capítulo 2 e exemplos introdutórios.
- Séries OHLC e Volume: seção 4.2.
- FinancialVol(Boolean, Boolean): seção 20.53, página impressa 306.
- Trades(): seção 20.147, página impressa 431.
- VWAP(Periodo): seção 20.151, página impressa 435; período 1 = diário.
- Date() e Time(): capítulo 16; usar o horário do candle para lógica histórica, não o relógio do sistema.

## 4. Estado de validação

### P1-001 — OHLC

- **Compilação:** PASS — usuário confirmou que `LSD_P1_001_OHLC.src` compilou no Profit One 5.0.4.43.
- **Ambiente observado:** Profit One 5.0.4.43; gráfico WINFUT WINZ26 60000T, conforme captura enviada.
- **Execução/plots:** PENDENTE — a captura mostra o gráfico após a compilação, mas não permite confirmar isoladamente que os quatro plots Open, High, Low e Close estão visíveis e coincidentes com os candles.
- **Evidência:** captura de tela enviada pelo usuário em 2026-12-06; não foi exibida mensagem de erro do compilador.
- **Conclusão:** primeira dependência OHLC aceita pelo compilador nesse ambiente. Ainda não equivale à validação de todos os valores em execução.

### P1-002 — Volume

- **Compilação:** PASS — usuário confirmou que `LSD_P1_002_VOLUME.src` compilou no Profit One 5.0.4.43.
- **Execução/plot:** PASS parcial — a captura mostra o indicador LSD com uma série plotada e escala numérica, consistente com a execução do indicador.
- **Validação numérica:** PENDENTE — ainda não foi comparado candle a candle com a série de volume nativa do Profit.
- **Evidência:** captura de tela enviada pelo usuário em 2026-12-06.
- **Conclusão:** o acesso à série Volume compila e produz saída visual; a equivalência numérica com a referência nativa ainda precisa ser confirmada.

### P1-003 — Trades()

- **Compilação:** PASS — usuário confirmou que `LSD_P1_003_TRADES.src` compilou no Profit One 5.0.4.43.
- **Execução/plot:** PASS parcial — a captura mostra uma série numérica plotada, com valores próximos de 60 mil em diversos segmentos e redução nos trechos finais/parciais.
- **Contexto do gráfico:** WINFUT em gráfico de 60000T. Como o gráfico é baseado em contagem de negócios, os valores observados próximos de 60 mil são coerentes com esse contexto, mas não constituem validação independente da função.
- **Validação numérica:** PENDENTE — comparar Trades() barra a barra com a ferramenta Negócios ou fonte nativa equivalente, confirmando unidade e tratamento de barras incompletas.
- **Evidência:** captura de tela enviada pelo usuário em 2026-12-06.
- **Conclusão:** a função compila e produz saída visual no ambiente-alvo; equivalência numérica ainda não certificada.

### P1-004 — FinancialVol(False, False)

- **Compilação:** PASS — usuário confirmou que `LSD_P1_004_FINANCIALVOL.src` compilou no Profit One 5.0.4.43.
- **Execução/plot:** PASS parcial — a captura mostra uma série numérica plotada e escala abreviada em bilhões.
- **Validação numérica:** PENDENTE — comparar barra a barra com o Volume Financeiro nativo, confirmando unidade, moeda, inclusão de contratos e tratamento de barras incompletas.
- **Evidência:** captura de tela enviada pelo usuário em 2026-12-06.
- **Conclusão:** a chamada FinancialVol(False, False) compila e produz saída visual no ambiente-alvo. Não considerar a unidade ou a equivalência econômica validadas apenas pela escala do gráfico.

### P1-005 — VWAP(1)

- **Compilação:** PASS — usuário confirmou que `LSD_P1_005_VWAP_DAILY.src` compilou no Profit One 5.0.4.43.
- **Execução/plot:** PASS parcial — a captura mostra uma linha contínua laranja sobre o gráfico WINFUT, compatível com a saída do indicador VWAP(1).
- **Comparação visual:** PENDENTE — a captura não identifica uma VWAP nativa independente para comparação direta.
- **Validação de sessão:** PENDENTE — a linha visível não comprova que o cálculo começou às 09:00 BRT nem que excluiu a pré-abertura.
- **Evidência:** captura de tela enviada pelo usuário em 2026-12-06.
- **Conclusão:** VWAP(1) compila e gera saída visual no ambiente-alvo. Não aprovar ainda seu uso no núcleo até confirmar equivalência e âncora temporal.

### P1-006 — Quantity

- **Compilação:** PASS — usuário confirmou a compilação de `LSD_P1_006_QUANTITY.src` no Profit One.
- **Ambiente observado:** Profit One 5.0.4.43; gráfico WINFUT em contexto de 60.000 negócios, conforme captura enviada em 2026-12-06.
- **Execução/plot:** PASS parcial — a captura mostra uma série laranja plotada no painel do indicador LSD, com escala numérica própria.
- **Validação numérica:** PENDENTE — não há comparação lado a lado com a série nativa de quantidade/contratos negociados por candle.
- **Evidência:** captura de tela enviada pelo usuário em 2026-12-06; versão 5.0.4.43 visível na interface.
- **Conclusão:** `Quantity` compila e produz saída visual no Profit One 5.0.4.43. Não certificar ainda equivalência numérica com a referência nativa.

### P1-007 — QuantityVol(False, False)

- **Compilação:** PASS — usuário confirmou a compilação de `LSD_P1_007_QUANTITYVOL.src` no Profit One 5.0.4.43.
- **Execução/plot:** PASS parcial — a captura mostra uma série numérica plotada no painel LSD, com escala compatível com grandezas de quantidade.
- **Validação numérica:** PENDENTE — não há comparação lado a lado com o indicador nativo Volume Quantidade, nem prova de equivalência barra a barra com `Quantity`.
- **Evidência:** captura enviada pelo usuário em 2026-12-06; versão 5.0.4.43 visível na interface.
- **Conclusão:** `QuantityVol(False, False)` compila e produz saída visual no Profit One. A equivalência numérica e o efeito dos parâmetros ainda precisam ser medidos.

### Evidência adicional — candle WINFUT de abertura regular

- **Resumo exibido pelo Profit:** 04/12/2026 09:03:02.
- **OHLC:** abertura 171.160; máxima 171.450; mínima 170.620; fechamento 170.775.
- **Atividade:** volume financeiro 7,22B; 60.000 negócios; contratos negociados 211,25k.
- **Amplitude:** 830 pontos.
- **Leitura:** a captura documenta um candle 60000T com resumo às 09:03:02, após a abertura regular das 09:00. É evidência útil do comportamento real do gráfico no início do pregão.
- **Limite da evidência:** o resumo isolado não mostra a hora de início do candle nem o valor do pulso NovoDia na mesma barra. Portanto, complementa, mas não substitui, a confirmação visual de alinhamento entre o primeiro candle da nova data e o evento `Date <> Date[1]`.
- **Evidência enviada pelo usuário:** 2026-12-06.

### P1-009 — NEW_DAY por Date <> Date[1]

- **Compilação:** PASS — usuário confirmou a compilação de `LSD_P1_009_NEW_DAY.src` no Profit One 5.0.4.43.
- **Execução/plot:** PASS — a captura mostra o sinal em nível 0 na maioria das barras e um pulso isolado em nível 1 na transição de data do histórico apresentado.
- **Validação semântica:** PASS parcial — o comportamento visual é compatível com evento de uma barra quando `Date` difere de `Date[1]`. Para certificar integralmente, conferir que o pulso ocorre exatamente na primeira barra da nova data e apenas uma vez por mudança de data.
- **Evidência:** captura enviada pelo usuário em 2026-12-06; gráfico WINFUT 60000T e Profit One 5.0.4.43.
- **Conclusão:** a regra fornecida pelo usuário compila e produz o pulso esperado. A lógica está aprovada para integrar como detector de mudança de data, mantendo o gate independente de 09:00 BRT.

### P1-008 — Session Gate com TimeExchange()

- **Compilação:** PASS — usuário confirmou a compilação de `LSD_P1_008_SESSION_GATE.src` no Profit One 5.0.4.43.
- **Execução/plot:** PASS parcial — a captura mostra o valor 1,00 constante no painel, indicando que o gate está ativo nas barras visíveis.
- **Validação temporal:** PENDENTE — a imagem não apresenta candles anteriores às 09:00 da sessão atual; portanto, não demonstra a transição 0 → 1 nem comprova a exclusão da pré-abertura.
- **Evidência:** captura enviada pelo usuário em 2026-12-06; versão 5.0.4.43 visível na interface.
- **Conclusão:** a expressão baseada em `TimeExchange()` compila e gera saída. A regra temporal só será aprovada após observar barras antes e depois das 09:00, preferencialmente incluindo o candle que atravessa o limite em gráfico 60000T.

## 5. Correção semântica após leitura integral dos tópicos pertinentes do Manual NTSL 4.4

A seção 4.2 define `Quantity` como contratos negociados por candle e `Volume` como volume financeiro. As seções 20.53 e 20.102 definem respectivamente `FinancialVol` (volume financeiro) e `QuantityVol` (volume quantidade). Portanto, P1-002 e P1-004 validam duas APIs da dimensão financeira, não duas dimensões independentes. Foi criada a auditoria `docs/NTSL_SEMANTIC_AUDIT_4.4.md` e adicionados testes P1-006/007/008 para Quantity, QuantityVol e gate de sessão.

O Manual define `Date()` como data do candle (seção 16.15, p. 119), `Time()` como hora de abertura do candle (seção 16.55, p. 166) e `TimeExchange()` como hora no timezone da bolsa (seção 16.56, p. 167). O gate WINFUT 09:00 BRT usa `TimeExchange()`. Correção após observação do usuário: não presumir que uma barra 60000T começa antes das 09:00 e termina depois. A sessão regular começa às 09:00 BRT; qualquer hipótese de candle atravessando a fronteira depende de comportamento observado no Profit One, não de conjectura. A lógica do LSD não descartará barras por esse cenário hipotético.

## 6. Correção de premissa temporal — 2026-12-06

O usuário corrigiu a hipótese de barra 60000T das 08:58 às 09:03: não tratar esse cenário como fato. Para o WINFUT, a sessão regular B3 começa às 09:00 BRT. O teste P1-008 compilou e plotou 1,00 nas barras visíveis; falta apenas observar a transição em histórico que inclua horário anterior à abertura. Não criar descarte de barra de fronteira sem evidência concreta do comportamento do Profit.

## 7. Regra de novo dia definida pelo usuário

A detecção de mudança de data deve seguir exatamente a lógica fornecida pelo usuário:

```pascal
NovoDia := false;
if Date <> Date[1] then
  NovoDia := true;
```

Esse evento reinicializa os estados e acumuladores diários na primeira barra com nova data. É distinto do gate de sessão: a acumulação de dados de mercado só é habilitada a partir de `TimeExchange() >= 900` (09:00 BRT). Foi criado o smoke test `src/ntsl/tests/LSD_P1_009_NEW_DAY.src`; compilação no Profit One ainda não confirmada.

## 8. Próximo marco

Comparar Quantity e QuantityVol com os indicadores nativos antes de escolher a fonte quantitativa. Validar o gate com histórico que inclua pré-abertura e sessão regular; depois definir política da barra de fronteira. Só então implementar VWAP própria e máquina de estados. Depois:
1. validar reset diário com Date()/Time() do candle;
2. implementar a máquina de estados do sweep/reclaim/acceptance;
3. integrar somente métricas cuja semântica e disponibilidade estejam comprovadas.




## 9. Primeira implementação integrada — LSD-CORE-ONE V1.0.0-ALPHA

Arquivo criado na branch `main`:
- `src/ntsl/core/LSD_CORE_ONE_V1_0_0.src`

### Escopo implementado

1. Detecção de novo dia exatamente pela regra `Date <> Date[1]` fornecida pelo usuário.
2. Reset dos estados e extremos quando a data muda.
3. Sessão operacional habilitada somente quando `TimeExchange() >= 900`.
4. Inicialização da máxima e mínima na primeira barra operacional processada.
5. Atualização dos extremos usando somente barras após a ativação da sessão.
6. Plot 1/2 para máxima/mínima; Plot 3/4 para marcar novos extremos.

### Limites explícitos

- **Compilação:** PASS — usuário confirmou compilação no Profit One 5.0.4.43 em 2026-12-06.
- **Execução visual:** PASS parcial — captura mostra as linhas horizontais/escada da máxima e mínima intradiárias sobre o gráfico WINFUT 60000T.
- **Validação funcional completa:** pendente — confirmar reset entre datas e ausência de plots antes das 09:00 em replay/histórico que contenha a transição.
- Novos extremos não são classificados como sweep confirmado.
- Não há reclaim, acceptance, confirmação estrutural, expiração ou VWAP própria nesta build.
- A barra de inicialização às 09:00 define os extremos iniciais com High/Low da própria barra.
- O código não envia ordens e não usa funções de Pro/Ultra/Scalper.

### Próximo gate

Validar em replay/histórico: ausência de plots antes das 09:00; início dos níveis na sessão; máxima nunca decresce; mínima nunca cresce; novo dia limpa os extremos e a sessão só reativa às 09:00. Verificar também se Plot 3/4 marcam exclusivamente novos extremos.


## 10. LSD-CORE-ONE V1.1.0-ALPHA — Sweep Candidate / Reclaim

Arquivo criado na branch `main`:
- `src/ntsl/core/LSD_CORE_ONE_V1_1_0_SWEEP.src`

### Organização modular

1. Novo Dia / Reset — usa literalmente `Date <> Date[1]`.
2. Controle de Sessão — ativa cálculos a partir de `TimeExchange() >= 900`.
3. Liquidity Mapping — congela máxima/mínima conhecidas antes de atualizar os extremos da barra atual.
4. Sweep Candidate — detecta excursão mínima configurável em ticks além da referência anterior.
5. Reclaim Observed — registra retorno do fechamento para o lado anterior da referência.
6. Plotagem — níveis, sweep superior/inferior, reclaim superior/inferior e barra ambígua que viola ambos os lados.

### Parâmetros iniciais

- `HorarioAbertura = 900`;
- `TickSize = 5.0` pontos para o perfil WINFUT;
- `ExcursaoMinimaTicks = 1`;
- opções independentes para exibir níveis, sweep e reclaim.

### Limites e riscos a validar

- Código ainda não compilado pelo usuário nesta versão.
- O evento usa OHLC da barra; não representa sequência de negócios nem prova intenção de caça-stop.
- Reclaim usa fechamento estritamente além do lado anterior da referência.
- A barra que viola máxima e mínima é marcada como ambígua; não inferir a ordem intrabar.
- Não há janela de expiração, acceptance, confirmação estrutural ou classificação de reversão nesta versão.
- Testar atualização intrabar/replay, repetição de eventos, reset diário e níveis da sessão.
- O parâmetro de tick é explícito; confirmar 5 pontos no instrumento/série utilizada antes de qualquer calibração diferente.

### Próximo gate

Compilar no Profit One 5.0.4.43 e testar em WINFUT 60000T. Validar visualmente cada plot e cenários controlados de sweep superior, sweep inferior, reclaim, dupla violação e reset de novo dia.


## 11. Teste isolado — bandas dinâmicas de 2%

Em 2026-12-06, após correção explícita do usuário de 20% para **2%**, foi criado o arquivo independente:

- `src/ntsl/tests/LSD_P1_023_BANDAS_DINAMICAS_2PCT.src`

### Especificação

- Banda superior: `MaximaSessao * 1.02`.
- Banda inferior: `MinimaSessao * 0.98`.
- A máxima e a mínima são acumuladas desde a ativação operacional às 09:00 BRT.
- A banda superior acompanha novos topos da sessão; a inferior acompanha novos fundos.
- Novo dia reseta os extremos e as bandas usando a regra `Date <> Date[1]`.
- O teste exibe separadamente os extremos e as bandas.
- O parâmetro `DesvioPercentual` inicia em 2.0 e permite teste controlado sem alterar o código.
- O arquivo é isolado: não modifica nem substitui `LSD_CORE_ONE_V1_1_0_SWEEP.src`.
- Não classifica sweep/reclaim, não envia ordens e não usa PRINT/ConsoleLog.

**Estado:** arquivo e documentação adicionados ao repositório. Compilação e replay ainda aguardam validação do usuário no Profit One 5.0.4.43. A banda percentual é uma referência de extensão; não é, por si só, sinal de Liquidity Sweep ou reversão.
