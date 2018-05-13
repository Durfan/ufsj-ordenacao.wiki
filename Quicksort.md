* É o algoritmo de ordenação interna mais rápido que se conhece para uma ampla variedade de situações;
* Provavelmente é o mais utilizado;
* A idéia básica é dividir o problema de ordenar um conjunto com n itens em dois problemas menores;
* Os problemas menores são ordenados independentemente;
* Os resultados são combinados para produzir a solução final.

* A parte mais delicada do método é o processo de partição;
* O vetor A[Esq..Dir] é rearranjado por meio da escolha arbitrária de um pivô x;
* O vetor A é particionado em duas partes:
    * A parte esquerda com chaves menores ou iguais a x;
    * A parte direita com chaves maiores ou iguais a x.