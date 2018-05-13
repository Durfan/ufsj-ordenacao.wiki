* É uma extensão do algoritmo de ordenação por inserção.  
Problema com o algoritmo de ordenação por inserção:
    * Troca a posição dos itens adjacentes para determinar o ponto de inserção;
    * São efetuadas n−1 comparações e movimentações quando o menor item está na posição mais à direita no vetor.
* O método de Shell contorna este problema permitindo trocas de registros distantes um do outro;
* Os itens separados de h posições são rearranjados;
* Todo h-ésimo item leva a uma seqüência ordenada;
* Tal sequência é dita estar h-ordenada.

|                  | 1 | 2 | 3 | 4 | 5 | 6 |
|------------------|---|---|---|---|---|---|
| Chaves iniciais: | O | R | D | E | N | A |
| h=4              | N | A | D | E | O | R |
| h=2              | D | A | N | E | O | R |
| h=1              | D | E | O | R | N | A |