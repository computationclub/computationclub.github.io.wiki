## Notes

### Big Picture

Two related algorithms for game playing:

* [Minimax](https://en.wikipedia.org/wiki/Minimax);
* [Alpha-beta pruning](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning).

Specifically for games that:

* Are [zero-sum](https://en.wikipedia.org/wiki/Zero-sum_game) (viz. the win and loss of players balance each other out, e.g. one player wins, the other loses);
* Have [perfect information](https://en.wikipedia.org/wiki/Perfect_information) (viz. the computer can see all players’ moves, nothing is hidden).

Minimax is an algorithm for **minimising** the **maximum** possible loss (assuming your opponent will make the best move possible and always attempting to minimise your own loss).

Alpha-beta pruning is a technique used to optimise the Minimax algorithm.

### British Museum Algorithm

(Not in the chapter but might be useful to set the scene.)

Could represent a game from a single player’s perspective as a tree with the root node as the starting board and then all possible moves as branches with each level alternating between players. If the game is simple enough, could use the [British Museum algorithm](https://en.wikipedia.org/wiki/British_Museum_algorithm) to solve: calculate **all** possible moves and choose the move that is most likely to result in a win for the player.

In reality, most games have trees far too large to make this computationally efficient (or even possible). Chess has around 10<sup>120</sup> leaf nodes which would take longer than the age of the universe in nanoseconds multiplied by the number of atoms in the universe to evaluate.

Good way to size a game is to look at its **branching factor** _b_ (how many branches does a node have) and its **depth** _d_ (how many levels does the tree have to its terminal nodes). As our strategy relies on evaluating each terminal node (to determine whether it is a win for the player or not), we can use the number of terminal nodes as a measure of our work.

The number of terminal nodes in a tree is given by _b<sup>d</sup>_. So for the following tree:

```
      o
   /     \
  o       o
 / \     / \
o   o   o   o
```

_b_ = 2, _d_ = 2, so the number of terminal nodes is _b<sup>d</sup>_ = 2<sup>2</sup> = 4.

### Minimax

#### Simple game

```
MAX        o
        /     \
MIN    o       o
      / \     / \
     2   7   1   8
```

Imagine a simple game where the player wants to achieve the **maximum** score and their opponent wants to achieve the **minimum** score.

Starting at the terminal nodes, we choose the **minimum** value as it benefits the opponent (which wants the smallest possible number):

```
MAX        o
        /     \
MIN    2       o
      / \     / \
     2   7   1   8

MAX        o
        /     \
MIN    2       1
      / \     / \
     2   7   1   8
```

We then choose the **maximum** value for the player:

```
MAX        2
        /     \
MIN    2       1
      / \     / \
     2   7   1   8
```

This shows that the best move for the player to make would be to go the left. Note that this doesn’t give the player the maximum possible value in the game (8) but actually represents the adversarial nature of the game whereby the opponent will want to win also.

#### Ruby example

A Ruby example of the game above might be implemented like so:

```ruby
def minimax(node, depth, maximizing_player)
  return node.value if depth.zero? || node.terminal?

  if maximizing_player
    best_value = -Float::INFINITY
    node.children.each do |child|
      value = minimax(child, depth - 1, false)
      best_value = [best_value, value].max
    end
  else
    best_value = Float::INFINITY
    node.children.each do |child|
      value = minimax(child, depth - 1, true)
      best_value = [best_value, value].min
    end
  end

  best_value
end

class Node
  attr_reader :value, :children

  def initialize(value: nil, children: [])
    @value = value
    @children = children
  end

  def terminal?
    children.empty?
  end
end

origin = Node.new(
  children: [
    Node.new(
      children: [
        Node.new(value: 2),
        Node.new(value: 7)
      ]
    ),
    Node.new(
      children: [
        Node.new(value: 1),
        Node.new(value: 8)
      ]
    )
  ]
)

puts minimax(origin, 2, true)
#=> 2
```

### Alpha-beta pruning

The deeper we can go in the game tree the better informed our move so it would be beneficial to optimise which parts of the tree we need to explore. Ideally, we wouldn’t need to evaluate **all** terminal nodes, just ones that are relevant to us.

If we evaluate each terminal in turn, we can actually avoid exploring entire branches of the tree like so:

```
MAX        o
        /     \
MIN    o       o
      / \     / \
     2   o   o   o
```

The first value we evaluate is 2 so the **minimising** opponent immediately knows that it will pick a value that is less than or equal to 2 (as it will pick the smallest possible value):

```
MAX        o
        /     \
MIN   <=2      o
      / \     / \
     2   o   o   o
```

Upon evaluating the next terminal, we see that the value must be 2 as 7 is larger than 2 and therefore not a better move.

```
MAX        o
        /     \
MIN    2       o
      / \     / \
     2   7   o   o
```

With that, the maximiser knows it must pick a value greater than or equal to 2 to win:

```
MAX       >=2
        /     \
MIN    2       o
      / \     / \
     2   7   o   o
```

We then evaluate the next terminal:

```
MAX       >=2
        /     \
MIN    2       o
      / \     / \
     2   7   1   o
```

The minimiser knows it will pick a value less than or equal to 1:

```
MAX       >=2
        /     \
MIN    2     <=1
      / \     / \
     2   7   1   o
```

Now the maximiser knows that if it goes to the right, it can’t do better than 1 (as the minimiser will result in a value that is **at most** 1) and it knows if it goes left it can get at least 2 so it can exclude that entire branch of the tree from the calculation.

```
MAX       2
        / 
MIN    2 
      / \ 
     2   7
```

#### Ruby example

An example of Minimax with alpha-beta pruning in Ruby for the above game is as follows:

```ruby
def alphabeta(node, depth, a, b, maximizing_player)
  return node.value if depth.zero? || node.terminal?

  if maximizing_player
    value = -Float::INFINITY
    node.children.each do |child|
      value = [value, alphabeta(child, depth - 1, a, b, false)].max
      a = [a, value].max
      break if b <= a
    end
  else
    value = Float::INFINITY
    node.children.each do |child|
      value = [value, alphabeta(child, depth - 1, a, b, true)].min
      b = [b, value].min
      break if b <= a
    end
  end

  value
end

class Node
  attr_reader :value, :children

  def initialize(value: nil, children: [])
    @value = value
    @children = children
  end

  def terminal?
    children.empty?
  end
end

origin = Node.new(
  children: [
    Node.new(
      children: [
        Node.new(value: 2),
        Node.new(value: 7)
      ]
    ),
    Node.new(
      children: [
        Node.new(value: 1),
        Node.new(value: 8)
      ]
    )
  ]
)

puts alphabeta(origin, 2, -Float::INFINITY, Float::INFINITY, true)
#=> 2
```

### Position evaluator

Not discussed in detail in the chapter, this is sometimes referred to as a [heuristic](https://en.wikipedia.org/wiki/Heuristic) evaluation function, taking the state of the game and determining whether a player is advantaged or not and assigning a numeric value (e.g. a particular “position” may be measured as `+7` for the red player if it is advantageous).

This will be different for each game and there may be different heuristics for different games (how can you measure how advantageous a particular position is in Chess?)

Simplest possible implementation is to only use the position evaluator on the terminal leaf nodes of the game tree: assign values for win (e.g. 1), lose (e.g. -1) or draw (e.g. 0) with respect to the player and the Minimax algorithm can still work using only that. More complicated games (e.g. with trees too large to fit in memory) will require the evaluator to run on intermediate nodes.

### See also

* [6. Search: Games, Minimax, and Alpha-Beta, MIT OpenCourseWare](https://www.youtube.com/watch?v=STjW3eH0Cik);
* [Let’s Learn Python #21 - Min Max Algorithm, Trevor Payne](https://www.youtube.com/watch?v=fInYh90YMJU);
* [An Exhaustive Explanation of Minimax, a Staple AI Algorithm, Daniel Higginbotham](http://www.flyingmachinestudios.com/programming/minimax/);
* [Tic Tac Toe: Understanding The Minimax Algorithm, Jason Fox](http://neverstopbuilding.com/minimax).