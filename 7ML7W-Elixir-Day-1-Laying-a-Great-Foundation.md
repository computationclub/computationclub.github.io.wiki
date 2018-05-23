# Table of Contents

* [Pre-meeting notes](#pre-meeting-notes)
* [The meeting](#the-meeting)

# Pre-meeting notes

## Chapter 4: Elixir

Selling Elixir as a mix of:

* Functional programming
* Distributed programming
* "Sugar"

### Day 1: Laying a Great Foundation

Immediately the "Ruby-ish" examples raise questions:

* [`IO.puts`](https://hexdocs.pm/elixir/IO.html#puts/2) vs [`puts`](http://ruby-doc.org/core-2.5.1/Kernel.html#method-i-puts), what does this mean there is no implicit [`Kernel`](http://ruby-doc.org/core-2.5.1/Kernel.html) equivalent? (But then where is [`is_tuple`](https://hexdocs.pm/elixir/Kernel.html#is_tuple/1) defined? Looks like there _is_ a `Kernel` but `puts` is not in it)
* `and` rather than `&&`? (seems like both work in the console)
* `Enum.at [], 0`, does this mean everything is not an object (e.g. why isn't `at` on `[]`?)

The single-line `if` statement is odd:

```elixir
if 5 > 4, do: IO.puts "You wanted the truth!"
```

The `do:` looks like a hash map, e.g.

```elixir
if(5 > 4, { do: IO.puts "You wanted the truth!" })
```

But then it's clearly not evaluated at that point, what is the evaluation strategy here?

Pattern matching/destructuring seems fair enough.

Shorthand anonymous function syntax seems very similar to Clojure:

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

The pipe/threading syntax might have been better introduced _after_ named functions?

The syntax of [`put_in`](https://hexdocs.pm/elixir/Kernel.html#put_in/2) is pretty interesting compared to Clojure's `assoc-in`:

```elixir
iex(1)> book = %{title: "Programming Elixir", author: %{first: "David", last: "Thomas"}}
%{author: %{first: "David", last: "Thomas"}, title: "Programming Elixir"}
iex(4)> put_in book.author.first, "Dave"
%{author: %{first: "Dave", last: "Thomas"}, title: "Programming Elixir"}
```

```clojure
user=> (def book {:title "Programming Elixir" :author {:first "David" :last "Thomas"}})
#'user/book
user=> (assoc-in book [:author :first] "Dave")
{:title "Programming Elixir", :author {:first "Dave", :last "Thomas"}}
```

It seems that `put_in` with two arguments is a macro version of [a three argument version which is basically identical to Clojure](https://hexdocs.pm/elixir/Kernel.html#put_in/3):

```elixir
iex(5)> put_in book, [:author, :first], "Dave"
%{author: %{first: "Dave", last: "Thomas"}, title: "Programming Elixir"}
```

Odd that Elixir's lists are linked lists and don't steal one of Clojure's most powerful data structures: the vector (which are really Hash-Array Mapped Tries) which gives you better complexity for random access (log32N).

It looks like using `|` to construct lists requires a list on the right-hand side (e.g. `[0 | [1]]`) but trying to construct one with a single element also returns something:

```elixir
iex(12)> [0 | 1]
[0 | 1]
```

What is this?

`for` comprehensions seem identical to Clojure's:

```elixir
iex(13)> for x <- [1, 2, 3], do: x
[1, 2, 3]
iex(14)> for x <- [1, 2], y <- [3, 4], z <- [5], do: {x, y, z}
[{1, 3, 5}, {1, 4, 5}, {2, 3, 5}, {2, 4, 5}]
iex(15)> for x <- [1, 2], y <- [3, 4], z <- [5], x + y < 5, do: {x, y, z}
[{1, 3, 5}]
```

```clojure
user=> (for [x [1 2 3]] x)
(1 2 3)
user=> (for [x [1 2] y [3 4] z [5]] [x y z])
([1 3 5] [1 4 5] [2 3 5] [2 4 5])
user=> (for [x [1 2] y [3 4] z [5] :when (< (+ x y) 5)] [x y z])
([1 3 5])
```

## Exercises

* Elixir language home page: https://elixir-lang.org/
* Elixir's build tool, Mix: https://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html
* Elixir project on GitHub: https://github.com/elixir-lang/elixir
* `Enum`: https://hexdocs.pm/elixir/Enum.html#content
* `List`: https://hexdocs.pm/elixir/List.html#content
* `String`: https://hexdocs.pm/elixir/String.html#content
* Elixir forum (replaced the mailing list): https://elixirforum.com/
* Calling Erlang functions from Elixir: https://elixir-lang.org/crash-course.html#calling-functions

Calculating the hypotenuse of a triangle requires not only a sprinkling of Pythagorus but also knowing how to use Erlang's `math` module from inside Elixir:

```elixir
defmodule Triangle do
  def hypotenuse({opposite, adjacent}) do
    :math.sqrt(:math.pow(opposite, 2) + :math.pow(adjacent, 2))
  end
end
```

Recursively measuring the length of a list:

```elixir
defmodule RecursiveList do
  def length([]) do
    0
  end

  def length([_ | tail]) do
    1 + RecursiveList.length(tail)
  end
end
```

And a tail-recursive version:

```elixir
defmodule TailRecursiveList do
  def length(list) do
    length(list, 0)
  end

  def length([], n) do
    n
  end

  def length([_ | tail], n) do
    length(tail, n + 1)
  end
end
```

# The meeting

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-05-22/bread.jpg)

After a bread-less meeting was narrowly avoided due to the heroic efforts of [@tuzz] and [@charlieegan3], [@tomstuart] kicked off the meeting in our new surroundings of the [Unboxed](https://unboxed.co/) office.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-05-22/group.jpg)

We began by running through the initial "Ruby++" examples given in the book:

```elixir
IO.puts "It's B-29s, bub."
```

[@tomstuart] was hoping this would also work in Ruby but, alas:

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

We glossed over the one-line `if` statement syntax (`if 1 < 2, do: IO.puts "Woo"`) and what it means for the evaluation strategy of Elixir, contenting ourselves that our adventures with macros in the next chapter might reveal all.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-05-22/panorama.jpg)

It was time for adventures in pattern matching.

* Are pipes macros? Is `10 |> inc.() |> dec.()` literally rewritten as `dec.(inc.(10))` by a macro?
 > [Yes it is a macro](https://github.com/elixir-lang/elixir/blob/v1.6.5/lib/elixir/lib/kernel.ex#L3142), but it's not just rewriting quite like that, because it works on non anonymous functions. The pipe is also an infix operator, there are a limited number of them that you can define for yourself.
* Using pattern matching instead of guards for the `Square.area/2` example, e.g. `def area({w, w})`
* Pattern matching maps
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
