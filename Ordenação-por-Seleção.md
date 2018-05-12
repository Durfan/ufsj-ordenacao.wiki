## Algoritmo:

1. Selecione o menor item do vetor;
1. Troque-o com o item da primeira posição do vetor;
1. Repita essas duas operações com os n−1 itens restantes, depois com os n−2 itens, até que reste apenas um elemento.

|                  |   1   |   2   |   3   |   4   |   5   |   6   |
|------------------|-------|-------|-------|-------|-------|-------|
| Chaves iniciais: |   O   |   R   |   D   |   E   |   N   |   A   |
| i=1              | **A** |   R   |   D   |   E   |   N   | **O** |
| i=2              |   A   | **D** | **R** |   E   |   N   |   O   |
| i=3              |   A   |   D   | **E** | **R** |   N   |   O   |
| i=4              |   A   |   D   |   E   | **N** | **R** |   O   |
| i=5              |   A   |   D   |   E   |   N   | **O** | **R** |

## Complexidade

O(n) = n log n