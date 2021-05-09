# Welcome to the Project_Smart_Agent wiki!

## 8 Puzzle Game


### Ambiente

{Peça(x,y)}, em que (x,y) = 0 é a posição vazia. As demais contém valores de 1 a 8.


### Espaço de Estados
O jogo inicia-se em uma configuração aleatória do tabuleiro (a0). A cada movimento de jogo, altera-se o espaço de estados, criando um novo espaço de estado (an), com novas possibilidades de movimentos.

**Estado Inicial**

a0 = {(0,0) = 1, (0, 1) = 4,  (0,2) = 3, (1, 0) = 7, 
(1, 1) = 0, (1,2) = 6, (2, 0) = 5, (2, 1) = 8, (2,2) = 2}


![a0](https://github.com/ErikaAlcantara/Project_Smart_Agent/blob/main/src/Images/a0_small.png)

**Estado Intermediário**

[IMG]

**Estado Objetivo**

an = {(0,0) = 1, (0, 1) = 2,  (0,2) = 3, (1, 0) = 8, 
(1, 1) = 0, (1,2) = 4, (2, 0) = 7, (2, 1) = 6, (2,2) = 5}

![goal](https://github.com/ErikaAlcantara/Project_Smart_Agent/blob/main/src/Images/goal_state.png)


### Ações

    def mover(tabuleiro, peça[x][y], vazio[x][y]):

          peça[x][y], vazio[x][y] = vazio[x][y], peça[x][y]   

Ao clicar em uma peça, a peça vazio troca de posição com aquela.

**Restrições**

    def jogada_valida(tabuleiro, x , y):   
 
        se vazio[x] != x e vazio[y] !=y:

            retorna Falso

        ou se abs(vazio[x] - x) > 1:

            retorna Falso

        ou se abs(vazio[x] - y) > 1:

            retorna Falso

        ou: 

            retorna Verdadeiro
 

Não é permitido mover peças na diagonal, ou peças que não forem vizinhas.


### Espaço de Estados

O grafo abaixo representa espaços de estados possíveis, a partir de um estado inicial. Demonstra-se até o terceiro nível apenas para ilustrar. Os estados já visitados não são representados.

![space states](https://github.com/ErikaAlcantara/Project_Smart_Agent/blob/main/src/Images/space_states.png)

**Partindo do Objetivo**

Partindo do estado objetivo, o grafo fica da seguinte forma:

Obs: Foi escolhido um caminho aleatório apenas a título de ilustração.

[IMG]

