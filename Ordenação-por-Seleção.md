1. Selecione o menor item do vetor;
1. Troque-o com o item da primeira posição do vetor;
1. Repita essas duas operações com os `n−1` itens restantes, depois com os `n−2` itens, até que reste apenas um elemento.

|                    |   1   |   2   |   3   |   4   |   5   |   6   |
|--------------------|-------|-------|-------|-------|-------|-------|
| Chaves iniciais:   |   O   |   R   |   D   |   E   |   N   |   A   |
| `i=1`              | **A** |   R   |   D   |   E   |   N   | **O** |
| `i=2`              |   A   | **D** | **R** |   E   |   N   |   O   |
| `i=3`              |   A   |   D   | **E** | **R** |   N   |   O   |
| `i=4`              |   A   |   D   |   E   | **N** | **R** |   O   |
| `i=5`              |   A   |   D   |   E   |   N   | **O** | **R** |

```c
#define MAX_TAM 50

typedef int ChaveTipo;
typedef int Indice;

typedef struct Item {
    ChaveTipo chave;
    /* outros componentes */
} Item;

typedef Item Vetor[MAX_TAM + 1];

void selecao(Vetor a, Indice *n) {
    Indice i, j, min;
    Item x;
    for (i = 1; i <= *n - 1; i++) {
        min = i;
        for (j = i + 1; j <= *n; j++) {
            if (a[j].chave < a[min].chave) {
                min = j;
            }
        }
        x = a[min];
        a[min] = a[i];
        a[i] = x;
    }
}
```

***

### Considerações sobre o algoritmo:

**Vantagens**

* Custo linear no tamanho da entrada para o número de movimentos de registros;
* É o algoritmo a ser utilizado para arquivos com registros muito grandes;
* É muito interessante para arquivos pequenos.

**Desvantagens**

* O fato de o arquivo já estar ordenado não ajuda em nada, pois o custo continua quadrático;
* O algoritmo **não é estável**.