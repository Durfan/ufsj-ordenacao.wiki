Em cada passo a partir de i=2 faça:

1. Selecione o i-ésimo item da seqüência fonte;
1. Coloque-o no lugar apropriado na sequência destino de acordo com o critério de ordenação.

|                  |   1   |   2   |   3   |   4   |   5   |   6   |
|------------------|-------|-------|-------|-------|-------|-------|
| Chaves iniciais: | **O** |   R   |   D   |   E   |   N   |   A   |
| i=2              | **O** | **R** |   D   |   E   |   N   |   A   |
| i=3              | **D** | **O** | **R** |   E   |   N   |   A   |
| i=4              | **D** | **E** | **O** | **R** |   N   |   A   |
| i=5              | **D** | **E** | **N** | **O** | **R** |   A   |
| i=6              | **A** | **D** | **E** | **N** | **O** | **R** |

***

### Vantagens

* Custo linear no tamanho da entrada para o número de movimentos de registros;
* É o algoritmo a ser utilizado para arquivos com registros muito grandes;
* É muito interessante para arquivos pequenos.

### Desvantagens

* O fato de o arquivo já estar ordenado não ajuda em nada, pois o custo continua quadrático;
* O algoritmo não é **estável**.