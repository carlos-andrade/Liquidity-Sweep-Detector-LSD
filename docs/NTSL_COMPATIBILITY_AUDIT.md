# Auditoria de Compatibilidade NTSL — LSD

**Fonte principal:** ManualNTSL_VERSÃO 4.4 — 03-08-2026  
**Data da revisão:** 2026-12-06  
**Plataforma mínima:** Profit One  
**Estado:** matriz documental; testes de compilação/execução pendentes

## 1. Decisão obrigatória

O LSD deve compilar e executar seu núcleo no Profit One. Nenhuma função exclusiva de Pro, Ultra, Scalper ou Automação Premium poderá ser dependência do núcleo One.

## 2. Matriz preliminar por função

| Função/dado | Disponibilidade no Manual 4.4 | Papel no LSD | Regra |
|---|---|---|---|
| OHLC / séries de preço | Funções básicas do editor | Núcleo | Obrigatório |
| Volume negociado | Funções básicas do editor | Núcleo | Obrigatório |
| Trades() | Todas as versões | Núcleo | Disponível documentalmente; validar no build |
| FinancialVol(False, False) | Todas as versões | Núcleo | Volume financeiro sem volume projetado; validar unidade e comportamento |
| VWAP(1) | Todas, exceto Vector Basic e BA One | Núcleo | Profit One enquadra-se documentalmente; validar sessão e reset |
| VWAPDate() | Todas, exceto Vector Basic e BA One | Extensão de VWAP | Data precisa ser constante; não usar para data dinâmica sem verificar restrição |
| AskPrice() / BidPrice() | Todas as versões | L1 | Disponível documentalmente; validar assinatura/feed |
| AskSize() / BidSize() | Todas as versões | L1 | Disponível documentalmente; validar atualização |
| BookSpread() | Todas as versões | L1 | Disponível documentalmente |
| BuyOfferCount() | Todas as versões | L1 complementar | Contagem não equivale à quantidade agregada |
| AgressionVolBuy() | Pro, Ultra ou módulo Scalper | Extensão Delta | Não usar no núcleo One |
| AgressionVolSell() | Pro, Ultra ou módulo Scalper | Extensão Delta | Não usar no núcleo One |
| AgressionVolBalance() | Pro, Ultra ou módulo Scalper | Extensão Delta | Não usar no núcleo One |
| AccAgressSaldo() | Pro, Ultra ou módulo Scalper | Extensão Delta | Não usar no núcleo One |
| VolumeAtPrice() | Profit Ultra e Automação Premium ou superior | Extensão avançada | Fora do núcleo V1-One |

### Observação sobre FinancialVol

O manual declara FinancialVol(VolumeProjetado, SoAgressores) disponível em todas as versões. O parâmetro SoAgressores depende do opcional Plugin Tape Reading; sem o opcional, o manual informa que o cálculo permanece como False, independentemente do argumento. Para o núcleo One, usar a modalidade sem projeção e sem filtro por agressores, e validar no compilador.

### Observação sobre VWAP

O manual declara VWAP(Periodo) disponível em todas as versões, exceto Vector Basic e BA One; Periodo = 1 corresponde à VWAP diária. O Profit One não é listado entre as exceções. Ainda assim, validar o comportamento na sessão efetiva do WINFUT.

### Observação sobre L1

Ask/Bid Price, Size e BookSpread estão documentados como disponíveis em todas as versões. Isso não comprova frequência de atualização suficiente para OFI. L1 será usado inicialmente como contexto de spread e tamanho, e OFI somente após comprovar sequência temporal confiável.

## 3. Perfis de compilação

### LSD-CORE-ONE

Deve usar somente recursos disponíveis no Profit One:
- OHLC e volume;
- Trades();
- FinancialVol(False, False);
- VWAP(1);
- referências e estrutura intraday;
- detecção de sweep, reclaim, acceptance e confirmação.

A implementação deve ser submetida a compilação real no Profit One. Se algum recurso documentado falhar no build/licença do usuário, ele será desativado sem impedir o restante do núcleo.

### LSD-BOOK-L1 (opcional)

Pode usar AskPrice, BidPrice, AskSize, BidSize e BookSpread após teste de atualização. Não declarar OFI a partir de snapshots estáticos.

### LSD-DELTA-PRO (opcional)

Pode incorporar agressão e delta em versões Pro/Ultra com funções disponíveis. Não exigir módulo Scalper.

### LSD-ULTRA-EXT (opcional)

Pode incorporar VolumeAtPrice e recursos adicionais. Não altera o núcleo quando ausente.

## 4. Testes obrigatórios no Profit One

1. Confirmar Editor de Estratégias e compilação de indicador mínimo.
2. Compilar OHLC, volume, Trades(), FinancialVol(False, False) e VWAP(1) em scripts mínimos separados.
3. Comparar Trades() com a ferramenta Negócios.
4. Comparar FinancialVol com indicador nativo Volume Financeiro, usando a mesma configuração.
5. Comparar VWAP(1) com a VWAP diária visual e verificar reinício na sessão.
6. Testar Ask/Bid/Size/Spread e registrar frequência/estabilidade.
7. Testar abertura, leilões, gaps, ausência de negócios e troca de contrato.
8. Testar replay e histórico.
9. Confirmar que núcleo continua compilando sem Delta e VolumeAtPrice.
10. Registrar versão/build, licença, feed e mensagens do compilador.

## 5. Limites técnicos

- L1 não é L2.
- BidSize/AskSize são snapshots, não histórico de eventos.
- Trade Delta/Cumulative Delta não é OFI.
- OFI exige sequência de mudanças das melhores ofertas e fórmula explícita.
- Volume total e volume financeiro não identificam lado agressor.
- VolumeAtPrice não é requisito do Profit One.
- Disponibilidade documental não garante granularidade histórica ou frequência de atualização.
- Não depender de função exclusiva de Pro/Ultra/Scalper no núcleo.

## 6. Fontes

- ManualNTSL_VERSÃO 4.4 — 03-08-2026, biblioteca do projeto: seções 20.53 FinancialVol, 20.147 Trades, 20.151 VWAP, 20.8 AgressionVolBuy e capítulo 21 Funções de Livro.
- Nelogica, Documentação NTSL: https://ajuda.nelogica.com.br/hc/pt-br/articles/360046443212-Documentação-NTSL-Compilado-de-funções-e-instruções-de-usabilidade
- Nelogica, Editor de Estratégias: https://ajuda.nelogica.com.br/hc/pt-br/articles/9165042993691-Editor-de-Estratégias-Crie-estratégias-próprias-através-do-Profit

## 7. Conclusão

O Profit One é a plataforma mínima obrigatória. O Manual 4.4 documenta no conjunto de versões compatíveis recursos importantes para o núcleo: Trades, FinancialVol e VWAP diária. Agressão classificada e VolumeAtPrice permanecem extensões de produtos superiores. Compilação e execução na instalação real continuam pendentes.
