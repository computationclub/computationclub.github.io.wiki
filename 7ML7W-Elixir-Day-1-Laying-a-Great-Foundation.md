# The meeting

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-05-22/bread.jpg)

After a bread-less meeting was narrowly avoided due to the heroic efforts of [@tuzz] and [@charlieegan3], [@tomstuart] kicked off the meeting in our new surroundings of the [Unboxed](https://unboxed.co/) office.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-05-22/group.jpg)

We began by running through the initial "Ruby++" examples given in the book:

```elixir
IO.puts "It's B-29s, bub."
```

[@tomstuart] was hoping this would work verbatim in Ruby but, alas:

```ruby
> IO.puts "It's B-29s, bub."
NoMethodError: private method `puts' called for IO:Class
from (pry):1:in `__pry__'
```

A little cheating produced what we had hoped for:

```ruby
> IO.send :puts, "It's B-29s, bub."
It's B-29s, bub.
```

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-05-22/zoom.jpg)

We took the example of `Enum.at [], 0` as an opportunity to flag the fact that Elixir is a functional language and, unlike Ruby, functions are typically defined in top-level modules rather than as methods on objects directly (that is, the example is not `[].at(0)`).

We glossed over the one-line `if` statement syntax (`if 1 < 2, do: IO.puts "Woo"`) which looked mighty like a single function call with some sort of hash as a second argument, e.g.

```elixir
if(1 < 2, [ do: IO.puts "Woo" ])
```

However, this immediate raises questions about the evaluation strategy of Elixir (e.g. why doesn't that immediately print `Woo` to the screen?). We contented ourselves that our adventures with macros in the next chapter might reveal all so we needn't dwell yet.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-05-22/panorama.jpg)

It was time for adventures in pattern matching.

We had much fun figuring out the rules of pattern matching in Elixir, e.g. that matching only works on the _left_ hand side of an expression:

```elixir
iex(4)> 10 = foo
** (CompileError) iex:4: undefined function foo/0

iex(4)> foo = 10
10
iex(5)> 10 = foo
10
```

We had even more fun pattern matching tuples:

```elixir
iex(6)> {city, :uk} = {:london, :uk}
{:london, :uk}
iex(7)> {city, :usa} = {:london, :uk}
** (MatchError) no match of right hand side value: {:london, :uk}
```

We also discussed whether the use of the underscore `_` was somehow _special_ in pattern match or just another arbitrary identifier. We suspected that, like in other languages, it _was_ handled especially so that duplicates are permitted. Typically, using the same unbound variable multiple times on the left-hand side of a match places a constraint on those variables all having the same value, e.g.

```elixir
iex(9)> {clothing, fruit, fruit} = {:hat, :apple, :banana}
** (MatchError) no match of right hand side value: {:hat, :apple, :banana}

iex(9)> {clothing, fruit, fruit} = {:hat, :apple, :apple} 
{:hat, :apple, :apple}
```

However, an underscore `_` can be used multiple times to represent _different_ values:

```elixir
iex(10)> {clothing, _, _} = {:hat, :apple, :apple}        
{:hat, :apple, :apple}
```

We briefly discussed the chapter's coverage of re-using the same local variable to represent different values but no one seemed to think it was particularly interesting or noteworthy and so we merrily moved on! (It did later seem that this detour was meant to set up a discussion of whether Elixir's ergonomics/"sugar" are worth it or not.)

We now found ourselves in familiar land: functions!

We noted the calling syntax for anonymous functions in Elixir seemed very familiar to Ruby's for `Proc`s, e.g.

```elixir
iex(11)> inc = fn(x) -> x + 1 end
#Function<6.99386804/1 in :erl_eval.expr/5>
iex(12)> inc.(1)
2
```

```ruby
[1] pry(main)> inc = ->(x) { x + 1 }
=> #<Proc:0x00007fa0e9d98140@(pry):1 (lambda)>
[2] pry(main)> inc.(1)
=> 2
```

We encountered the first obvious influence from Clojure: the short-hand anonymous function syntax:

```elixir
iex(3)> &(&1 + 1)
#Function<6.99386804/1 in :erl_eval.expr/5>
iex(5)> (&(&1 + 1)).(2)
3
```

```clojure
user=> #(+ % 1)
#object[user$eval1775$fn__1776 0x60d2c344 "user$eval1775$fn__1776@60d2c344"]
user=> (#(+ % 1) 2)
3
```

We then encountered another powerful feature inspired by [Clojure's threading macros](https://clojure.org/guides/threading_macros): Elixir's pipe operator `|>`:

```elixir
10 |> inc.() |> inc.() |> dec.()
```

```clojure
(-> 10 inc inc dec)
```

We had a brief discussion about the odd syntax here: are we literally calling `inc.()` with no arguments? We wondered whether this would have been simpler if we'd seen named functions first which would lead to this slightly less noisy version:

```elixir
10 |> inc |> inc |> dec
```

Again, we were pretty confident this was some macro shenanigans. Perhaps the example above is literally rewritten by the pipe operator into the non-pipelined version we saw earlier in the chapter:

```elixir
dec.(inc.(inc.(10)))
```

 > [Yes it is a macro](https://github.com/elixir-lang/elixir/blob/v1.6.5/lib/elixir/lib/kernel.ex#L3142), but it's not just rewriting quite like that, because it works on non anonymous functions. The pipe is also an infix operator, there are a limited number of them that you can define for yourself.

Eager to see named functions, we moved onto modules and flexed our pattern matching muscles by looking at one of the example modules and wondering if we could improve it:

```elixir
defmodule Square do
  def area({w, h}) when w == h do
    Rectangle.area({w, w})
  end
end
```

Our suggested alternative:

```elixir
defmodule Square do
  def area({w, w}) do
    Rectangle.area({w, w})
  end
end
```

It worked!

We then had even _more_ pattern matching fun with maps by trying to pull out sub-maps. [@tomstuart] rolled up his sleeves and immediately tried this beauty:

```elixir
iex(13)> book = %{title: "Programming Elixir", author: %{first: "David", last: "Thomas"}}
%{author: %{first: "David", last: "Thomas"}, title: "Programming Elixir"}
iex(14)> %{author: author = %{last: "Thomas"}, title: "Programming Elixir"} = book
%{author: %{first: "David", last: "Thomas"}, title: "Programming Elixir"}
iex(15)> author
%{first: "David", last: "Thomas"}
```

* The `put_in` macro
* The symmetry of list construction and destructuring with `[x, y, z | tail]`
* Keyword lists and Ruby's `assoc` and `rassoc` methods on arrays
* Default arguments

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-05-22/lists.jpg)

Recursively finding the maximum of a list:

```elixir
defmodule MyFunctions do
  def maximum([head]) do
    head
  end

  def maximum([head | tail]) do
    maximum_of_tail = maximum(tail)

    if head > maximum_of_tail do
      head
    else
      maximum_of_tail
    end
  end
end
```

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-05-22/cheers.jpg)

# Thanks

Thanks to [@elenatanasoiu] and [Unboxed](https://unboxed.co/) for hosting and providing beverages, to [@tuzz], [@charlieegan3] and [@dkandalov] for bread, dips and snacks and to [@tomstuart] for driving and REPL shenanigans.

[@tuzz]: https://github.com/tuzz
[@charlieegan3]: https://github.com/charlieegan3
[@tomstuart]: https://github.com/tomstuart
[@elenatanasoiu]: https://github.com/elenatanasoiu
[@dkandalov]: https://github.com/dkandalov
