# Algoritmos e Estruturas de Dados

Alguns dos códigos que escrevi na disciplina de AED 1, na UFSCar, em C e C++. O repositório não reúne tudo o que fiz na matéria.

| Pasta | Exemplos |
|---|---|
| `pilha` | Pilha em vetor, contagem de elementos e consulta ao topo |
| `fila` | Fila circular em vetor e troca dos elementos entre duas filas |
| `arvore` | Árvore binária de busca com busca e inserção recursivas. A remoção ainda está incompleta |

## Como rodar

A partir da raiz do repositório, para a fila:

    cd fila
    g++ fila.cpp filaMain.cpp -o fila && ./fila

E para a pilha:

    cd pilha
    gcc pilha.c pilha_main.c -o pilha && ./pilha
