# Loteca MAE

Painel estático pessoal de análise da Loteca. HTML, CSS, JavaScript e JSON; sem servidor PHP ou banco de dados externo.

## Publicação
No GitHub, abra **Settings > Pages**, escolha **Deploy from a branch**, branch **main**, pasta **/(root)** e salve. Aguarde a publicação e confira a URL apresentada pelo GitHub.

## Atualização
- `dados/concursos.json`: índice e concurso vigente.
- `dados/1290.json`: dados dos 14 jogos, notícias, palpites e auditoria.
- Para novo concurso, crie um JSON com a mesma estrutura e acrescente-o ao índice.
- Use `null` ou texto vazio para valores não confirmados; não confundir com zero.
- Odds em decimal numérico; enquete em percentual numérico. Palpites com 1, X e 2 (ex.: 1X). Risco de cada coluna: normal, surpresa, zebra.
- O site consulta os JSONs a cada 30 segundos quando visível; a publicação dos commits pode levar mais tempo.

Este repositório é público. Não inclua credenciais, tokens ou dados privados. As análises são estimativas, não garantias de resultados.

## Interface
Menu inicial, tabela mãe, cartão, notícias, histórico, detalhes J01–J14 e impressão do cartão/tabela em PDF pelo navegador.
