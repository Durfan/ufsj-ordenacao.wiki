Possui o mesmo princípio de funcionamento da ordenação por seleção:

1. Selecione o menor item do vetor;
1. Troque-o com o item da primeira posição do vetor;
1. Repita estas operações com os `n−1` itens restantes, depois com os `n−2` itens, e assim sucessivamente.

* O custo para encontrar o menor (ou o maior) item entre n itens é `n−1` comparações;
* Isso pode ser reduzido utilizando uma fila de prioridades.

### Filas de Prioridades

É uma estrutura de dados na qual a chave de cada item reflete sua habilidade relativa de abandonar o conjunto de itens rapidamente.

**Aplicações:**

* SOs usam filas de prioridades, nas quais as chaves representam o tempo em que eventos devem ocorre;
* Métodos numéricos iterativos são baseados na seleção repetida de um item com maior (menor) valor;
* Sistemas de gerência de memória usam a técnica de substituir a página menos utilizada na memória principal por uma nova página.

**Operações:**

1. Construir uma fila de prioridades a partir de um conjunto com `n` itens;
1. Informar qual é o maior item do conjunto;
1. Retirar o item com maior chave;
1. Inserir um novo item;
1. Aumentar o valor da chave do item `i` para um novo valor que é maior que o valor atual da chave;
1. Substituir o maior item por um novo item, a não ser que o novo item seja maior;
1. Alterar a prioridade de um item;
1. Remover um item qualquer;
1. Ajuntar duas filas de prioridades em uma única.

**Lista linear ordenada:**

* Construir: `O(n log n)`;
* Inserir: `O(n)`;
* Retirar: `O(1)`;
* Ajuntar: `O(n)`.

**Lista linear não-ordenada:**

* Construir: `O(n)`;
* Inserir: `O(1)`;
* Retirar: `O(n)`;
* Ajuntar: `O(1)` para apontadores e `O(n)` para arranjos.