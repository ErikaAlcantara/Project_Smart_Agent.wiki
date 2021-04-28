# Welcome to the Project_Smart_Agent wiki!

## 8 Puzzle

### Ambiente

{Peça(x,y)}, em que (x,y) = 0 é a posição vazia. As demais contém valores de 1 a 8.


### Espaço de Estados
O jogo inicia-se em uma configuração aleatória do tabuleiro (a0). A cada movimento de jogo, altera-se o espaço de estados, criando um novo espaço de estado (an), com novas possibilidades de movimentos.

**Estado Inicial**

a0 = {(0,0) = 1, (0, 1) = 4,  (0,2) = 3, (1, 0) = 7, 
(1, 1) = 0, (1,2) = 6, (2, 0) = 5, (2, 1) = 8, (2,2) = 2}

![a0](https://github.com/Endo99/Project_Smart_Agent/blob/main/src/Images/a0_small.png)

**Estado Intermediário**


**Estado Objetivo**

an = {(0,0) = 1, (0, 1) = 2,  (0,2) = 3, (1, 0) = 8, 
(1, 1) = 0, (1,2) = 4, (2, 0) = 7, (2, 1) = 6, (2,2) = 5}

![goal](https://github.com/Endo99/Project_Smart_Agent/blob/main/src/Images/goal_state.png)

### Ações

Mover(Direcao), em que
Direcao = {Cima, Baixo, Esquerda, Direita}

Ao clicar em uma peça, a peça "vazio" assume a posição desta.

