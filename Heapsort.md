Possui o mesmo princípio de funcionamento da ordenação por seleção:

1. Selecione o menor item do vetor;
1. Troque-o com o item da primeira posição do vetor;
1. Repita estas operações com os `n−1` itens restantes, depois com os `n−2` itens, e assim sucessivamente.

* O custo para encontrar o menor (ou o maior) item entre n itens é `n−1` comparações;
* Isso pode ser reduzido utilizando uma fila de prioridades.