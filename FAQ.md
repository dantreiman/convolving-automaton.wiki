## Welcome to the convolving-automaton FAQ!


#### 1.  What is SmoothLife?

Chances are you've seen [Conway's Game of Life](http://www.conwaylife.com/wiki/Game_of_Life).  SmoothLife is one way to generalize conway's game of life to a continuous domain.

<img align="right" src="https://raw.githubusercontent.com/dantreiman/convolving-automaton/master/docs/images/Moore.png">
Lets start with Conway's game of life.  We'll begin by defining the 'inner neighborhood' M, and the 'outer neighborhood' N.  Next, let's define

    m = M
    n = ΣN.

We can write the Game of Life update rule as a function S(n,m) such that:

    S(n,m) = 0 ; n < 2
    S(n,m) = 0 ; n > 3
    S(n,m) = 1 ; m = 1, 1 < n < 4
    S(n,m) = 1 ; m = 1, n = 3

<img align="right" src="https://raw.githubusercontent.com/dantreiman/convolving-automaton/master/docs/images/Ring.png">

[Generalization of Conway's "Game of Life" to a continuous domain - SmoothLife](http://arxiv.org/abs/1111.1567).

#### 2.  What are the parameters? (b1, b2, d1, d2, etc...)