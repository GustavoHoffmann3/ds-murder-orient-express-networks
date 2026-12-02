# Base de Dados — Assassinato no Expresso do Oriente

## Arquivos
- `dados/interacoes.csv`: Eventos com metadados e resumo.
- `dados/personagens.csv`: dicionário de IDs e nomes canônicos.
- `dados/trechos_descartados.csv`: nove casos que ficaram fora do corpus principal.
- `dados/interacoes.txt`: formato mínimo de interações solicitado no enunciado.
- `dados/personagens.txt`: dicionário em texto.
- `dados/diagnostico.csv`: resumo das validações da base.

## Estrutura

### Padrão dos TXTs
- Cada linha de `interacoes.txt` contém quatro campos separados por espaço: `personagem1 personagem2 sinal ambiente`
- `personagens.txt` contém o dicionário integral, separado por ponto e vírgula: `id_personagem;nome_canonico`

### Padrão dos CSVs
Todos foram padronizados para:
- delimitador `;` (ponto e vírgula);
- codificação UTF-8 com BOM, para abrir corretamente no Excel;
- cabeçalho na primeira linha.

## Resultado das validações
- 125 interações.
- 22 personagens cadastrados.
- 18 personagens efetivamente utilizados.
- 4 personagens cadastrados sem ocorrência: FuncionarioTaurus, FuncionarioWagonLit, GeneralFrances, PorteiroTokatlian.
- Sinais: 52 positivos, 9 negativos e 64 neutros.
- IDs de interação únicos; nenhum campo vazio; nenhum ID de personagem inválido; nenhuma referência a personagem ausente; nenhum laço de personagem consigo mesmo; nenhuma linha integralmente duplicada.

## Escopo metodológico
A rede principal representa interações diretas registradas durante a narrativa. Fatos anteriores à viagem e explicações retrospectivas presentes em `trechos_descartados.csv` não foram incorporados como interações observadas. O notebook explica por que essa decisão limita a identificação dos responsáveis pelo crime e quais dados complementares seriam necessários para investigar essa hipótese.

## Execução
Mantenha a pasta `dados` no mesmo diretório do notebook. Instale, se necessário, `pandas`, `networkx`, `matplotlib` e `jupyter`. Abra o notebook e execute todas as células em sequência.
