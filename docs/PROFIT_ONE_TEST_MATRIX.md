# Matriz de Testes de Compatibilidade — Profit One

**Versão:** 0.3.0  
**Data:** 2026-12-06  
**Estado:** roteiro para execução manual na instalação do usuário

## 1. Objetivo

Comprovar que o LSD-CORE-ONE pode ser compilado e executado no Profit One, sem funções exclusivas de produtos superiores. O Manual NTSL 4.4 documenta Trades, FinancialVol(False, False) e VWAP(1) em versões compatíveis com Profit One; estes recursos precisam de teste real.

## 2. Ambiente a registrar

Antes dos testes, anotar:
- versão/build exata do Profit One: **5.0.4.43 (confirmada)**;
- tipo de licença: **Cliente (confirmado)**;
- sistema operacional;
- corretora/feed de dados;
- ativo e vencimento WINFUT;
- tipo de gráfico e periodicidade;
- data e horário do teste;
- conta simulação/real (não enviar ordens).

## 3. Sequência de testes

| ID | Teste | Resultado esperado |
|---|---|---|
| P1-001 | Abrir Editor de Estratégias | Editor acessível na licença Profit One |
| P1-002 | Compilar indicador mínimo com OHLC | **PASS — usuário confirmou compilação no Profit One 5.0.4.43; validação visual pendente** |
| P1-003 | Ler volume da barra | **PASS parcial — compilou e produziu plot; comparação numérica com série nativa pendente** |
| P1-004 | Validar tick size WIN | Preços e excursões múltiplos do tick |
| P1-005 | Criar máxima/mínima intraday | Níveis iniciam às 09:00 BRT |
| P1-006 | Reiniciar sessão | Estado e acumuladores do dia anterior são zerados às 09:00 |
| P1-007 | Calcular sweep superior/inferior | Excursão correta em ticks |
| P1-008 | Reclaim | Retorno classificado sem antecipação |
| P1-009 | Acceptance | Permanência além do nível classificada separadamente |
| P1-010 | VWAP(1) | **PASS parcial — compilou e produziu linha; comparação com VWAP nativa e reset da sessão pendentes** |
| P1-011 | Trades() | **PASS parcial — compilou e produziu plot; comparação barra a barra com Negócios nativo pendente** |
| P1-012 | Ask/Bid/Size/Spread | Compila; valores e frequência de atualização registrados |
| P1-013 | Replay | Estados não usam informação futura |
| P1-014 | Ausência de função opcional | Núcleo continua compilando e executando |
| P1-015 | FinancialVol(False, False) | **PASS parcial — compilou e produziu plot; comparação numérica/unidade com Volume Financeiro nativo pendente** |
| P1-016 | VWAP na abertura operacional | **PENDENTE — verificar se VWAP(1) inclui somente dados desde 09:00 BRT** |
| P1-017 | Série Quantity | **PASS parcial — compilou e gerou plot no Profit One 5.0.4.43; comparação numérica com a série nativa pendente** |
| P1-018 | QuantityVol(False, False) | **PASS parcial — compilou e gerou plot no Profit One 5.0.4.43; comparação com Volume Quantidade nativo pendente** |
| P1-019 | Session Gate por TimeExchange() | Compila e plota 1,00 nas barras visíveis; validar 0→1 em histórico que inclua período anterior às 09:00 |
| P1-020 | Novo dia por `Date <> Date[1]` | `NovoDia` verdadeiro apenas na primeira barra cuja data difere da barra anterior; reinicializar estados/acumuladores |
| P1-021 | LSD-CORE-ONE V1.0.0-ALPHA | **PASS compilação; PASS parcial visual** — compilou no Profit One 5.0.4.43 e exibiu níveis de máxima/mínima no WINFUT 60000T; replay de reset diário, gate pré-09:00 e marcadores de novo extremo ainda pendentes |
| P1-022 | LSD-CORE-ONE V1.1.0-ALPHA | Compila no Profit One; detecta sweep superior/inferior em excursão configurada; marca reclaim por fechamento; plota barra ambígua quando ambos os lados são violados; sem repetição indevida em atualização intrabar |
| P1-023 | Bandas dinâmicas de 2% — teste isolado | Compilar no Profit One 5.0.4.43; validar banda superior = máxima da sessão × 1,02 e banda inferior = mínima da sessão × 0,98; confirmar atualização apenas quando novos extremos surgem; confirmar reset por mudança de Date e início operacional às 09:00 |

## 4. Testes negativos

- Verificar no Profit One se o gráfico 60000T reinicia a formação das barras na transição de sessão às 09:00; não presumir barra atravessando a fronteira sem evidência.
- Sem negócios na barra.
- Dados de pré-abertura entre 08:55 e 09:00.
- Gap de preço na abertura.
- Leilão e transição de sessão.
- Barra que ultrapassa o nível e fecha de volta.
- Barra que atravessa nível superior e inferior no mesmo candle.
- Múltiplas violações do mesmo nível.
- Mudança de contrato/vencimento.
- Dados ausentes ou congelados.
- Função documentada não reconhecida pelo compilador do build instalado.

## 5. Evidência exigida

Para cada teste:
- código-fonte mínimo;
- captura ou log do compilador;
- valores observados;
- comparação com janela nativa do Profit;
- conclusão: PASS, FAIL ou NOT AVAILABLE;
- observações de versão/feed.

## 6. Regra de aprovação

P1-001 a P1-009, P1-013 e P1-014 são obrigatórios para aprovar o núcleo estrutural. P1-010, P1-011 e P1-015 devem ser testados por estarem documentados como disponíveis no Profit One; se falharem no build/licença efetivos, registrar a falha e ativar a degradação documentada. P1-012 é extensão L1 e não bloqueia o núcleo. P1-016 define se VWAP diária pode ser usada como contexto sem violar a regra de sessão. P1-017 recebeu PASS de compilação e PASS parcial de execução visual em 2026-12-06; a equivalência numérica com a série nativa de quantidade ainda não foi certificada. P1-018 recebeu PASS de compilação e PASS parcial de execução visual em 2026-12-06; a equivalência com Volume Quantidade nativo e Quantity ainda não foi certificada. P1-019 recebeu PASS de compilação e PASS parcial de execução: o plot mostrou 1,00 nas barras visíveis, mas não havia barras anteriores às 09:00 para verificar a transição 0→1. P1-020 foi especificado conforme regra fornecida pelo usuário; teste NTSL `LSD_P1_009_NEW_DAY.src` compilou e apresentou pulso isolado 0→1 na mudança de data, conforme captura de 2026-12-06. A confirmação do alinhamento exato com a primeira barra da nova data permanece como verificação final.

P1-021 recebeu PASS de compilação e PASS parcial de execução visual em 2026-12-06. A captura confirma linhas de níveis intradiários no gráfico WINFUT 60000T; não certifica, isoladamente, reset entre datas, ausência de plot antes das 09:00 ou comportamento dos marcadores Plot3/Plot4.

P1-022 criado; aguarda compilação e replay no Profit One 5.0.4.43.

P1-023 criado em 2026-12-06; o arquivo de teste isolado foi adicionado à árvore do projeto. Compilação e replay no Profit One 5.0.4.43 ainda não realizados pelo usuário. Não considerar as bandas validadas até comparar os valores plotados com as fórmulas e observar a atualização dos extremos.

Estado atualizado em 2026-12-06: P1-002 (OHLC) recebeu PASS de compilação; P1-003 (Volume) recebeu PASS de compilação e PASS parcial de execução visual. A comparação numérica da série Volume com o dado nativo permanece pendente. Trades() recebeu PASS de compilação e PASS parcial de execução visual; a comparação com Negócios nativo permanece pendente. FinancialVol(False, False) recebeu PASS de compilação e PASS parcial de execução visual; a comparação com Volume Financeiro nativo e a confirmação de unidade permanecem pendentes. VWAP(1) recebeu PASS de compilação e PASS parcial de execução visual; comparação com a VWAP nativa e validação da âncora às 09:00 BRT permanecem pendentes.
