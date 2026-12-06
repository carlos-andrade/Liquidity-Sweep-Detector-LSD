# Auditoria de Compatibilidade NTSL — LSD

**Fonte principal:** ManualNTSL_VERSÃO 4.4 — 03-08-2026  
**Data da revisão:** 2026-12-06  
**Plataforma mínima exigida:** Profit One  
**Plataformas adicionais:** Profit Pro e Profit Ultra  
**Estado:** matriz documental; testes de compilação/execução pendentes

## 1. Decisão obrigatória

O LSD deve compilar e executar seu núcleo no Profit One. A auditoria anterior, orientada ao Profit Pro, não atende ao requisito do projeto e fica substituída por esta matriz.

Nenhuma função identificada como exclusiva de Pro, Ultra, Scalper ou Automação Premium poderá ser dependência do núcleo One.

## 2. Matriz preliminar por função

| Função/dado | Disponibilidade descrita no manual 4.4 | Papel no LSD | Regra |
|---|---|---|---|
| OHLC / séries de preço | Funções básicas do editor | Núcleo | Obrigatório; validar sintaxe no One |
| Volume | Funções básicas do editor | Núcleo | Obrigatório |
| Trades() | Todas, conforme auditoria do manual | Núcleo opcional útil | Compilar e validar |
| AskPrice() / BidPrice() | Todas, conforme manual | L1 | Opcional até teste no One |
| AskSize() / BidSize() | Todas, conforme manual | L1 | Opcional até teste no One |
| BookSpread() | Todas, conforme manual | L1 | Opcional até teste no One |
| BuyOfferCount() | Todas, conforme manual | L1 complementar | Não equivale à profundidade agregada |
| VWAP(1) | Produtos Profit, exceto Vector Basic e BA One | Contexto | Esperada no Profit One; validar no build instalado e regra de sessão |
| VWAPDate() | Produtos Profit, exceto Vector Basic e BA One | Contexto customizado | Validar assinatura e limitações de parâmetro |
| AgressionVolBuy() | Pro, Ultra ou módulo Scalper | Extensão Delta | Não usar no núcleo One |
| AgressionVolSell() | Pro, Ultra ou módulo Scalper | Extensão Delta | Não usar no núcleo One |
| AgressionVolBalance() | Pro, Ultra ou módulo Scalper | Extensão Delta | Não usar no núcleo One |
| AccAgressSaldo() | Pro, Ultra ou módulo Scalper | Extensão Delta | Não usar no núcleo One |
| VolumeAtPrice() | Profit Ultra e Automação Premium ou superior | Extensão avançada | Fora do núcleo V1-One |

A disponibilidade acima reproduz a matriz documental levantada no ManualNTSL 4.4. O produto, build, licença e feed instalados precisam ser testados. Não se presume que a simples presença no manual garanta disponibilidade em todas as telas ou contextos de execução.

## 3. Perfis de compilação

### LSD-CORE-ONE

Deve usar somente funções confirmadas no Profit One. Escopo funcional:
- detectar rompimento de referência;
- medir excursão em ticks;
- medir retorno/reclaim e aceitação por preço;
- medir volume negociado;
- confirmar/infirmar estrutura;
- plotar estados e níveis;
- operar sem Delta, OFI ou L2.

### LSD-L1-ONE (opcional, após teste)

Pode usar melhor bid/ask, tamanho e spread se a compilação e atualização forem estáveis no Profit One. Um snapshot não permite calcular OFI de eventos.

### LSD-DELTA-PRO (opcional)

Pode incorporar agressão e delta se a licença Pro disponibilizar as funções e os testes confirmarem unidade, reset, granularidade e consistência. Não deve ser exigido para One.

### LSD-ULTRA-EXT (opcional)

Pode incorporar VolumeAtPrice ou recursos adicionais quando presentes. Não deve alterar o resultado do núcleo quando desativado.

## 4. Testes obrigatórios no Profit One

1. Confirmar que o Editor de Estratégias está disponível no produto/licença do usuário.
2. Criar e compilar um indicador mínimo com apenas OHLC, volume e funções básicas.
3. Testar VWAP(1), verificar valor, sessão e reset na abertura diária.
4. Testar Trades() e comparar com contador de negócios da plataforma.
5. Testar AskPrice, BidPrice, AskSize, BidSize e BookSpread, sem presumir atualização tick a tick.
6. Verificar comportamento em gráfico, replay e histórico.
7. Testar abertura de sessão, leilões, gaps, ausência de negócios e troca de contrato.
8. Registrar versão/build, licença, feed e mensagens do compilador.
9. Garantir que o núcleo compile quando todos os módulos Delta/L1/Ultra estiverem ausentes.
10. Garantir que módulos opcionais não sejam chamados por código-base incompatível.

## 5. Testes adicionais no Profit Pro

1. Verificar AgressionVolBuy e AgressionVolSell.
2. Comparar diferença entre agressão compradora e vendedora com função de saldo.
3. Testar AgressionVolBalance e AccAgressSaldo, sem assumir equivalência.
4. Verificar unidade (quantidade, financeiro ou negócios), reset, atualização e comportamento em replay.
5. Confirmar que não há dependência de módulo Scalper quando o recurso estiver licenciado no Pro.

## 6. Limites técnicos

- L1 não é L2.
- BidSize/AskSize são snapshots de tamanho no topo, não histórico de eventos.
- Trade Delta/Cumulative Delta não é OFI.
- OFI exige sequência de mudanças das melhores ofertas e fórmula explícita.
- Volume total não identifica lado agressor.
- VolumeAtPrice não é requisito do Profit One.
- Disponibilidade de função não garante granularidade histórica.
- NTSL pode não expor todos os eventos necessários a OFI completo; nesse caso, o módulo será excluído ou marcado como indisponível.

## 7. Fontes

- ManualNTSL_VERSÃO 4.4 — 03-08-2026, fornecido na documentação do projeto.
- Nelogica, Documentação NTSL: https://ajuda.nelogica.com.br/hc/pt-br/articles/360046443212-Documentação-NTSL-Compilado-de-funções-e-instruções-de-usabilidade
- Nelogica, Editor de Estratégias: https://ajuda.nelogica.com.br/hc/pt-br/articles/9165042993691-Editor-de-Estratégias-Crie-estratégias-próprias-através-do-Profit

## 8. Conclusão

O Profit One é a plataforma de referência para o núcleo LSD-CORE-ONE. O desenho funcional deve permanecer útil mesmo com dados OHLCV e sem agressão. As extensões L1, Delta e Ultra serão habilitadas somente após comprovação por produto e teste prático.
