# Testes mínimos NTSL — Profit One 5.0.4.43

**Projeto:** Liquidity Sweep Detector (LSD)  
**Status:** nove smoke tests compilados; P1-009 NEW_DAY compilado e com pulso visual observado  
**Ambiente-alvo:** Profit One 5.0.4.43 — licença Cliente

## Objetivo

Isolar cada dependência NTSL antes de integrá-la ao LSD-CORE-ONE. Cada arquivo deve ser criado/importado como indicador separado no Editor de Estratégias.

## Ordem de execução

1. `LSD_P1_001_OHLC.src` — séries Close, High, Low e Open.
2. `LSD_P1_002_VOLUME.src` — série Volume.
3. `LSD_P1_003_TRADES.src` — função Trades.
4. `LSD_P1_004_FINANCIALVOL.src` — FinancialVol(False, False).
5. `LSD_P1_005_VWAP_DAILY.src` — VWAP(1).
6. `LSD_P1_006_QUANTITY.src` — Quantity (contratos por candle).
7. `LSD_P1_007_QUANTITYVOL.src` — QuantityVol(False, False).
8. `LSD_P1_008_SESSION_GATE.src` — TimeExchange() >= 09:00 BRT.
9. `LSD_P1_009_NEW_DAY.src` — mudança de data com Date <> Date[1].

Não juntar os cinco testes em um único script. O isolamento permite identificar exatamente qual símbolo ou função não compila.

## Procedimento no Profit One

1. Abrir o Editor de Estratégias.
2. Criar um indicador novo.
3. Copiar o conteúdo de apenas um arquivo `.src`.
4. Compilar.
5. Se compilar, inserir em um gráfico intraday de WINFUT.
6. Comparar o resultado com a série/indicador nativo correspondente.
7. Registrar PASS, FAIL ou NOT AVAILABLE e guardar a mensagem exata do compilador.

## Critérios específicos

| Teste | Comparação/critério |
|---|---|
| OHLC | Quatro plots acompanham Close, High, Low e Open do candle |
| Volume | Plot acompanha volume financeiro por candle, conforme manual |
| Quantity | Plot acompanha contratos negociados por candle |
| QuantityVol | Comparar com indicador Volume Quantidade nativo |
| Session Gate | Gate fica 0 antes da abertura regular e 1 a partir de 09:00 BRT; validar no histórico real do Profit One |
| Novo dia | `NovoDia` fica verdadeiro na primeira barra cuja `Date` difere de `Date[1]`; os estados/acumuladores são reinicializados |
| Trades | Plot acompanha o indicador Negócios na mesma periodicidade |
| FinancialVol | Comparar com Volume Financeiro nativo, mantendo as mesmas opções |
| VWAP | Comparar com VWAP diária nativa e verificar horário/escopo do reset |

## Limites

- Segundo o Manual NTSL 4.4, `Volume` é volume financeiro; `Quantity` é quantidade de contratos por candle. Não confundir as duas séries.
- `FinancialVol` é uma função de volume financeiro; `QuantityVol` é a função de volume quantidade.

- Os arquivos não enviam ordens.
- Não utilizam PRINT nem ConsoleLog.
- Compilar não equivale a validar o valor retornado.
- O teste VWAP(1) não prova, sozinho, que a VWAP começa às 09:00 BRT. Essa verificação exige comparação explícita na abertura e durante o pregão.
- Se o Profit One rejeitar uma função, não substituir silenciosamente por uma aproximação. Registrar a incompatibilidade e rever a arquitetura.

## Registro de resultados

| Arquivo | Compilação | Execução | Evidência | Observação |
|---|---|---|---|---|
| OHLC | PASS | PENDENTE | Captura do usuário, 2026-12-06 | Compilou no Profit One 5.0.4.43; confirmar visualmente os quatro plots |
| Volume | PASS | PASS parcial | Captura do usuário, 2026-12-06 | Série plotada; comparar numericamente com Volume nativo |
| Trades | PASS | PASS parcial | Captura do usuário, 2026-12-06 | Série plotada em gráfico 60000T; comparar com Negócios nativo e conferir barras incompletas |
| FinancialVol | PASS | PASS parcial | Captura do usuário, 2026-12-06 | Série plotada; comparar numericamente com Volume Financeiro nativo e confirmar unidade |
| VWAP diária | PASS | PASS parcial | Captura do usuário, 2026-12-06 | Linha plotada; comparar com VWAP nativa e verificar âncora às 09:00 BRT |
| Quantity | PASS | PASS parcial | Captura do usuário, 2026-12-06 | Compilou e gerou série plotada; comparar numericamente com a referência nativa de quantidade |
| QuantityVol | PASS | PASS parcial | Captura do usuário, 2026-12-06 | Compilou e gerou série plotada; comparar com Volume Quantidade nativo e Quantity |
| Session Gate | PASS | PASS parcial | Captura do usuário, 2026-12-06 | Plot 1,00 nas barras visíveis; validar transição 0→1 em histórico anterior à abertura |
| New Day | PASS | PASS parcial | Captura do usuário, 2026-12-06 | Compilou; pulso isolado 0→1 observado na mudança de data; confirmar alinhamento exato com primeira barra da nova data |
