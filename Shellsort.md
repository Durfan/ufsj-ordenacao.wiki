* É uma extensão do algoritmo de ordenação por inserção.  
Problema com o algoritmo de ordenação por inserção:
    * Troca a posição dos itens adjacentes para determinar o ponto de inserção;
    * São efetuadas `n−1` comparações e movimentações quando o menor item está na posição mais à direita no vetor.
* O método de Shell contorna este problema permitindo trocas de registros distantes um do outro;
* Os itens separados de `h` posições são rearranjados;
* Todo `h-ésimo` item leva a uma seqüência ordenada;
* Tal sequência é dita estar `h-ordenada`.

Exemplo de utilização:

|                  | 1 | 2 | 3 | 4 | 5 | 6 |
|------------------|---|---|---|---|---|---|
| Chaves iniciais: | O | R | D | E | N | A |
| h=4              | N | A | D | E | O | R |
| h=2              | D | A | N | E | O | R |
| h=1              | D | E | O | R | N | A |

* Quando `h=1` Shellsort corresponde ao algoritmo de ordenação por inserção;
* Como escolher o valor de `h`:
    * Sequência para `h`:  
        `h(s)=3h(s−1)+1`, para `s>1`  
        `h(s)=1`, para `s=1`
* Knuth (1973) mostrou experimentalmente que esta seqüência é difícil de ser batida por mais de 20% em eficiência;
* A seqüência para `h` corresponde a `1`, `4`, `13`, `40`, `121`, `364`, `1093`, `3280`, ...

```c
#define MAX_TAM 50

typedef int ChaveTipo;
typedef int Indice;

typedef struct Item {
    ChaveTipo chave;
    /* outros componentes */
} Item;

typedef Item Vetor[MAX_TAM + 1];

void shellsort(Vetor a, Indice *n) {
    int i, j;
    int h = 1;
    Item x;
    do h = h * 3 + 1; while (h < *n);
    do { h = (h-1)/3;
        for (i = h + 1; i <= *n; i++) {
            x = a[i];
            j = i;
            while (a[j - h].chave > x.chave) {
                a[j] = a[j - h];
                j -= h;
                if (j <= h) break;
            }
            a[j] = x;
        }
    } while (h != 1);
}
```

### Considerações sobre o algoritmo:

* A implementação do Shellsort não utiliza registros sentinelas;
* Seriam necessários `h` registros sentinelas, uma para cada `h-ordenação`;
* A razão da eficiência do algoritmo ainda não é conhecida;
* Ninguém ainda foi capaz de analisar o algoritmo;
* A sua análise contém alguns problemas matemáticos muito difíceis, a começar pela própria sequência de incrementos;
* O que se sabe é que cada incremento não deve ser múltiplo do anterior;
* Conjecturas referente ao número de comparações para a seqüência de Knuth:
    * Conjectura 1: `C(n) = O(n1,25)`
    * Conjectura 2: `C(n) = O(n(ln n)2)`

**Vantagens**

* Shellsort é uma ótima opção para arquivos de tamanho moderado;
* Sua implementação é simples e requer uma quantidade de código pequena.

**Desvantagens**

* O tempo de execução do algoritmo é sensível à ordem inicial do arquivo;
* O método ****não é estável****.