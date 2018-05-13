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

### Considerações sobre o algoritmo:

* O processo de ordenação pode ser terminado pelas condições:
    1. Um item com chave menor que o item em consideração é encontrado;
    1. O final da seqüência destino é atingido à esquerda.  
    **Solução:** Utilizar um registro sentinela na posição zero do vetor.
* O número mínimo de comparações e movimentos ocorre quando os itens estão originalmente em ordem;
* O número máximo ocorre quando os itens estão originalmente na ordem reversa;
* É o método a ser utilizado quando o arquivo está "quase" ordenado;
* É um bom método quando se deseja adicionar uns poucos itens a um arquivo ordenado, pois o custo é linear;
* O algoritmo de ordenação por inserção é **estável**.