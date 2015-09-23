# Preamble

We welcomed new members to the group and enjoyed home-made scones thanks to Winna and macarons made from [Aquafaba](https://en.wikipedia.org/wiki/Aquafaba) thanks to Tom.

# The Chapter

We began by talking through the chapter, highlighting some of the potentially confusing terminology (the multiple meanings of "name") but appreciating the low-level array-based implementation of a search tree. We discussed the search algorithm described in the text with Chris L stepping through an example on the whiteboard. Paul then offered an alternate, recursive algorithm from [Cormen et al's "Introduction to Algorithms"](https://en.wikipedia.org/wiki/Introduction_to_Algorithms) which we translated to fit the book's notation:

![Paul explaining a recursive search algorithm](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-09-22/search-algorithm.jpg)

```ruby
def search(node, name)
  return node if node == nil || name == item(node)

  if name < item(node)
    return search(left(node), name)
  else
    return search(right(node), name)
  end
end
```

We then turned to the first exercise in the chapter asking what the worst shape for a tree might be and to develop an expression for the average complexity (in [Big O notation](https://en.wikipedia.org/wiki/Big_O_notation)) to search for any item in any arbitrary tree.

The former we quickly decided would be a tree that leans entirely to one side (e.g. with each node to the right of its parent), giving us `O(n)` complexity. We then discussed the best-case complexity given in the chapter in some detail:

```
l = ceil(log2 n)
```

![Chris working through complexity](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-09-22/search-complexity.jpg)

# Show & Tell

![Paul showing a Ruby implementation of an array-based tree](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-09-22/array-tree.jpg)

![Paul showing Jamie's visual implementation of searching](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-09-22/search-demo.jpg)

# Thanks

Thanks to Leo and Geckoboard for hosting and thanks to Winna and Tom for sharing their baked goods.