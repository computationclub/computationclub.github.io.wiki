## Notes

### Big Picture

Two related algorithms for game playing:

* [Minimax](https://en.wikipedia.org/wiki/Minimax);
* [Alpha-beta pruning](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning).

Specifically for games that:

* Are [zero-sum games](https://en.wikipedia.org/wiki/Zero-sum_game) (viz. the win and loss of players balance each other out, e.g. one player wins, the other loses);
* Have [perfect information](https://en.wikipedia.org/wiki/Perfect_information) (viz. the computer can see all players' moves, nothing is hidden).

Minimax is an algorithm for **minimising** the **maximum** possible loss (assuming your opponent will make the best move possible and always attempting to minimise your own loss).

Alpha-beta pruning is used to improve the Minimax algorithm.

### British Museum Algorithm

(Not in the chapter but might be useful to set the scene.)

Could represent a game from a single player's perspective as a tree with the root node as the starting board and then all possible moves as branches. If the game is simple enough, could use the [British Museum algorithm](https://en.wikipedia.org/wiki/British_Museum_algorithm) to solve: calculate *all* possible moves and choose the move that is most likely to result in a win for the player.

In reality, most games have trees far too large to make this computationally efficient (or even possible). Chess has around `10^120` leaf nodes which would take longer than the age of the universe in nanoseconds multiplied by the number of atoms in the universe to evaluate.

Good way to size a game is to look at its **branching factor** `b` (how many branches does a node have) and its **depth** `d` (how many levels does the tree have to its terminal nodes). As our strategy relies on evaluating each terminal node, we can use the number of terminal nodes as a measure of our work.

The number of terminal nodes in a tree is given by:

    b^d

So for the following tree:

```
      o
   /     \
  o       o
 / \     / \
o   o   o   o

b = 2
d = 2

number of terminal nodes = b^d = 2^2 = 4
```

### Minimax

#### Position evaluator

Not discussed in detail in the chapter, this is sometimes referred to as a [heuristic](https://en.wikipedia.org/wiki/Heuristic) evaluation function, taking the state of the game and determining whether a player is advantaged or not and assigning a numeric value (e.g. a particular "position" may be measured as `+7` for the red player if it is advantageous).

This will be different for each game and there may be different heuristics for different games (how can you measure how advantageous a particular position is in Chess?)

Simplest possible implementation is to only use the position evaluator on the terminal leaf nodes of the game tree: assign values for win (e.g. 1), lose (e.g. -1) or draw (e.g. 0) with respect to the player and the Minimax algorithm can still work using only that. More complicated games (e.g. with trees too large to fit in memory) will require the evaluator to run on intermediate nodes.

#### Simple game

```
      o
   /     \
  o       o
 / \     / \
2   7   1   8
```

Imagine a simple game where the player wants to achieve the *maximum* score and their opponent wants to achieve the *minimum* score.

Starting at the terminal nodes, we choose the *minimum* value as it benefits the opponent:

```
      o
   /     \
  2       o
 / \     / \
2   7   1   8

      o
   /     \
  2       1
 / \     / \
2   7   1   8
```

We then choose the *maximum* value for the player:

```
      2
   /     \
  2       1
 / \     / \
2   7   1   8
```

This shows that the best move for the player to make would be to go the left.

### See also

* [6. Search: Games, Minimax, and Alpha-Beta, MIT OpenCourseWare](https://www.youtube.com/watch?v=STjW3eH0Cik);
* [Let's Learn Python #21 - Min Max Algorithm, Trevor Payne](https://www.youtube.com/watch?v=fInYh90YMJU);
* [An Exhaustive Explanation of Minimax, a Staple AI Algorithm, Daniel Higginbotham](http://www.flyingmachinestudios.com/programming/minimax/);
* [Tic Tac Toe: Understanding The Minimax Algorithm, Jason Fox](http://neverstopbuilding.com/minimax).