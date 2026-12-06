# Requisitos de Dados — LSD

**Versão:** 0.1.0  
**Data:** 2026-12-06  
**Estado:** especificação preliminar para auditoria de fontes

## 1. Objetivo

Definir quais dados são necessários para distinguir uma violação de nível, uma possível cascata de ordens, absorção provável e reversão confirmada. A disponibilidade real em cada plataforma deve ser comprovada; não assumir que um indicador visual esteja acessível por NTSL.

## 2. Hierarquia de dados

| Prioridade | Campo | Uso | Condição |
|---|---|---|---|
| P0 | Timestamp de negócio/cotação | Ordenação temporal e sessão | Obrigatório |
| P0 | Preço negociado | Excursão, reclaim e aceitação | Obrigatório |
| P0 | OHLC por barra ou negócio | Estrutura e referências | Obrigatório |
| P0 | Volume negociado | Intensidade e normalização | Obrigatório |
| P1 | Lado agressor por negócio | Delta e agressão | Necessário para Delta confiável |
| P1 | Quantidade por negócio | Delta e intensidade | Necessário |
| P1 | Melhor bid/ask e quantidades | Spread e OFI no topo | Recomendado |
| P2 | Atualizações de livro e cancelamentos | OFI/eventos do book | Desejável para microestrutura mais completa |
| P2 | Profundidade em múltiplos níveis | Liquidez disponível e absorção contextual | Desejável |
| P2 | Volume financeiro | Valor negociado e contexto | Conforme campo/fórmula da fonte |
| P3 | VWAP por sessão | Contexto de valor intraday | Recomendado |
| P3 | VIX sincronizado | Regime externo de risco | Opcional |

## 3. Distinções que não podem ser violadas

### 3.1 Volume negociado

Quantidade efetivamente negociada. Não informa, isoladamente, qual lado iniciou a agressão nem quanto de liquidez passiva foi reposta.

### 3.2 Trade Delta

Diferença entre volume classificado como agressão compradora e volume classificado como agressão vendedora:

`Delta_t = AggBuyVolume_t - AggSellVolume_t`

A classificação do agressor depende da metodologia e qualidade da fonte.

### 3.3 Cumulative Delta

Acumulação do Trade Delta na janela definida. O reinício da acumulação deve seguir regra explícita de sessão; nunca misturar sessões por acidente.

### 3.4 Order Flow Imbalance (OFI)

Medida de desequilíbrio da oferta e demanda no livro, baseada em eventos de alteração das melhores ofertas (e, conforme definição, ordens, execuções e cancelamentos). Não equivale ao Trade Delta. A fórmula exata adotada deve ser versionada.

### 3.5 Profundidade

Quantidade disponível em níveis do livro. Uma fotografia estática não revela, sozinha, a sequência de cancelamentos, reposição ou execução. Para estudo de absorção, dados sequenciais são preferíveis.

## 4. Proxies quando faltam dados

Se houver apenas candles e volume:
- detectar apenas violação e retorno de preço;
- classificar evidência de absorção como indisponível;
- não fabricar Delta, OFI ou profundidade;
- marcar explicitamente a qualidade reduzida do evento.

Se houver negócios com agressor, mas não book:
- calcular Trade Delta;
- avaliar resposta do preço ao fluxo;
- não chamar Trade Delta de OFI.

Se houver book L1:
- calcular uma versão de OFI limitada ao melhor bid/ask, com fórmula documentada;
- registrar lacunas e frequência de atualização.

Se houver book L2/eventos:
- avaliar profundidade, reposição, cancelamento e impacto com maior granularidade.

## 5. Integridade e sincronização

Cada fonte deverá registrar:
- fornecedor, produto/feed e versão;
- timezone e precisão do timestamp;
- frequência de atualização;
- política de correção/cancelamento de negócios;
- classificação do agressor;
- cobertura de sessões e leilões;
- campos ausentes e taxa de lacunas;
- latência conhecida ou estimada;
- regras de rolagem do contrato;
- restrições de uso e armazenamento.

## 6. Regras específicas do WIN

A B3 informa tick mínimo de 5 pontos e valor de R$ 0,20 por ponto para WIN. A camada de normalização deve usar o tick vigente por contrato e validar os preços recebidos. Não presumir que regras de WIN sejam aplicáveis a WDO ou outros ativos.

Fonte: https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/renda-variavel/futuro-mini-de-ibovespa.htm

## 7. Compatibilidade Profit/NTSL — estado

Ainda não verificada. A documentação da Nelogica descreve o Cumulative Delta visual e seus modos de volume, mas isso não prova exposição programática equivalente em NTSL.

Fonte: https://ajuda.nelogica.com.br/hc/pt-br/articles/360048688752-Cumulative-Delta

Próxima tarefa técnica: mapear funções NTSL documentadas para OHLC, volume, agressão, negócios e VWAP; testar cada função em script mínimo na versão de Profit efetivamente utilizada; registrar diferenças entre Profit One/Pro e módulos.

## 8. Critério de qualidade do evento

Todo evento deve carregar um campo `data_quality_tier`:
- `TIER_0_BAR_ONLY`: candle/preço/volume, sem agressor;
- `TIER_1_TRADE_CLASSIFIED`: negócios e lado agressor;
- `TIER_2_L1_BOOK`: melhor bid/ask e quantidades;
- `TIER_3_ORDER_EVENTS`: eventos de livro/profundidade com sequência.

A tier não é nota de confiança estatística; apenas descreve a capacidade observacional da fonte.
