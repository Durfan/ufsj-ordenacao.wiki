* É o algoritmo de ordenação interna mais rápido que se conhece para uma ampla variedade de situações;
* Provavelmente é o mais utilizado;
* A idéia básica é dividir o problema de ordenar um conjunto com n itens em dois problemas menores;
* Os problemas menores são ordenados independentemente;
* Os resultados são combinados para produzir a solução final;
* A parte mais delicada do método é o processo de partição;
* O vetor `A[Esq..Dir]` é rearranjado por meio da escolha arbitrária de um pivô `x`;
* O vetor A é particionado em duas partes:
    * A parte esquerda com chaves menores ou iguais a `x`;
    * A parte direita com chaves maiores ou iguais a `x`.

### Algoritmo para o particionamento:

1. Escolha arbitrariamente um pivô `x`
1. Percorra o vetor a partir da esquerda até que `A[i] >= x`
1. Percorra o vetor a partir da direita até que `A[j] <= x`
1. Troque `A[i]` com `A[j]`
1. Continue este processo até os apontadores `i` e `j` se cruzarem

Ao final, o vetor `A[Esq..Dir]` está particionado de tal forma que:

* Os itens em `A[esq]`, `A[esq + 1]`, . . . , `A[j]` são menores ou iguais a `x`
* Os itens em `A[i]`, `A[i + 1]`, . . . , `A[dir]` são maiores ou iguais a `x`
* Ilustração do processo de partição:

|   1   |   2   |   3   |   4   |   5   |   6   |
|-------|-------|-------|-------|-------|-------|
|   O   |   R   | **D** |   E   |   N   |   A   |
|   A   |   R   | **D** |   E   |   N   |   O   |
|   A   | **D** |   R   |   E   |   N   |   O   |

* O pivô `x` é escolhido como sendo `A[(i+j)div2]`
* Como inicialmente `i=1` e `j=6`, então `x=A[3]=D`
* Ao final do processo de partição, `i` e `j` se cruzam em `i=3` e `j=2`

```c
#define MAX_TAM 50

typedef int ChaveTipo;
typedef int Indice;

typedef struct Item {
    ChaveTipo chave;
    /* outros componentes */
} Item;

typedef Item Vetor[MAX_TAM + 1];

void particionar(Indice esq, Indice dir, Indice *i, Indice *j, Vetor a) {
    Item x, w;
    *i = esq;
    *j = dir;
    x = a[(*i + *j) / 2]; /* obtem o pivo x */
    do {
        while (x.chave > a[*i].chave) (*i)++;
        while (x.chave < a[*j].chave) (*j)--;
        if (*i <= *j) {
            w = a[*i];
            a[*i] = a[*j];
            a[*j] = w;
            (*i)++; (*j)--;
        }
    } while (*i <= *j);
}
```

O anel interno do procedimento `particionar` é extremamente simples (razão pela qual o algoritmo Quicksort é tão rápido)

```c
void ordenar(Indice esq, Indice dir, Vetor a) {
    Indice i, j;
    particionar(esq, dir, &i, &j, a); 
    if (esq < j) ordenar(esq, j, a);
    if (i < dir) ordenar(i, dir, a);
}

void quicksort(Vetor a, Indice *n) {
    ordenar(1, *n, a);
}
```

Exemplo do estado do vetor em cada chamada recursiva do procedimento Ordena:

| Chaves iniciais: |   O   |   R   |   D   |   E   |   N   |   A   |
|------------------|-------|-------|-------|-------|-------|-------|
| 1                |   A   | **D** |   R   |   E   |   N   |   O   |
| 2                | **A** |   D   |       |       |       |       |
| 3                |       |       | **E** |   R   |   N   |   O   |
| 4                |       |       |       |   N   | **R** |   O   |
| 5                |       |       |       |       |   O   | **R** |
|                  |   A   |   D   |   E   |   N   |   O   |   R   |

***

### Considerações sobre o algoritmo:

**Vantagens**

* É extremamente eficiente para ordenar arquivos de dados;
* Necessita de apenas uma pequena pilha como memória auxiliar;
* Requer cerca de `n log n` comparações em média para ordenar `n` itens.

**Desvantagens**

* Pior caso: `O(n2)` comparações;
* Implementação é muito delicada e difícil: Um pequeno engano pode levar a efeitos inesperados para algumas entradas de dados;
* **Não é estável**.