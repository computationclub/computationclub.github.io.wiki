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

