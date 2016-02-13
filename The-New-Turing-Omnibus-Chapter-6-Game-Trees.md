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

### Minimax

#### Position evaluator

Not discussed in detail in the chapter, this is sometimes referred to as a [heuristic](https://en.wikipedia.org/wiki/Heuristic) evaluation function, taking the state of the game and determining whether a player is advantaged or not and assigning a numeric value (e.g. a particular "position" may be measured as `+7` for the red player if it is advantageous).

This will be different for each game and there may be different heuristics for different games (how can you measure how advantageous a particular position is in Chess?)

Simplest possible implementation is to only use the position evaluator on the terminal leaf nodes of the game tree: assign values for win (e.g. 1), lose (e.g. -1) or draw (e.g. 0) with respect to the player and the Minimax algorithm can still work using only that. More complicated games (e.g. with trees too large to fit in memory) will require the evaluator to run on intermediate nodes.

### See also

* [6. Search: Games, Minimax, and Alpha-Beta, MIT OpenCourseWare](https://www.youtube.com/watch?v=STjW3eH0Cik);
* [Let's Learn Python #21 - Min Max Algorithm, Trevor Payne](https://www.youtube.com/watch?v=fInYh90YMJU);
* [An Exhaustive Explanation of Minimax, a Staple AI Algorithm, Daniel Higginbotham](http://www.flyingmachinestudios.com/programming/minimax/);
* [Tic Tac Toe: Understanding The Minimax Algorithm, Jason Fox](http://neverstopbuilding.com/minimax).