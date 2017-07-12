![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-07-11/group.jpg)

## Introduction to Parser Combinators

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-07-11/james-board.jpg)

We began the meeting by welcoming attendees new and old and [James](https://github.com/jcoglan) kicked things off by recapping his [introduction to parser combinators](https://blog.jcoglan.com/2017/07/06/introduction-to-parser-combinators/).

> The idea behind parser combinators is that each common operation in a parser can be implemented by a function, and then those functions can be combined into more elaborate operations. In general, a combinator is a function that takes an input state, typically the text to be parsed and an offset representing how far into the string you’ve already scanned. If the combinator matches the input at the current offset, it returns a parse tree and a new state: the text with the offset moved to the end of the text matched by the combinator. If it fails, it returns nothing, or the state it was given, depending on what’s most convenient for your implementation.

After explaining the core concept of parser combinators (covered more thoroughly in the aforementioned blog post) and touching on the issue of [precedence and associativity in recursive descent](https://blog.jcoglan.com/2017/07/07/precedence-and-associativity-in-recursive-descent/), James introduced six useful combinators that he'd already implemented ahead of the meeting for us to mob with:

* `str(string, &action)`: match a literal string `string` and perform some `action` with the resulting tree;
* `chr(pattern, &action)`: match some character class `pattern` (e.g. `a-z`) and perform some `action` with the resulting tree;
* `seq(*parsers, *action)`: match a contiguous sequence of other combinators `parsers` and perform some `action` with the resulting tree;
* `rep(parser, n, *action)`: match another combinator `parser` at least `n` times and perform some `action` with the resulting tree;
* `alt(*parsers, &action)`: attempt to match the given combinators `parsers` in order and perform some `action` on the first matching combinator;
* `ref(name)`: an indirect reference to a named combinator, allowing us to form recursive matches.

## Mobbing Time

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-07-11/mudge-driving.jpg)

With the core concepts in place, we decided to mob a parser for the `arith` language introduced in the early chapters of "Types and Programming Languages". Specifically, this minimal language:

```
t = true
    false
    t
    succ t
    pred t
    iszero t
    if t then t else t
```

Our first goal being to parse the following expression:

```
if iszero pred succ 0 then true else false
```

Into our own representation using Ruby classes like so:

```ruby
If.new(IsZero.new(Pred.new(Succ.new(Zero))), True, False)
```

We began by implementing the "constants" of our language, `0`, `true` and `false` by writing [some RSpec tests](https://github.com/computationclub/parser-combinators/blob/master/spec/parser_spec.rb#L134-L144) and choosing some representation of our terms as plain Ruby objects.

Using [James' existing `ParserCombinators` library](https://github.com/computationclub/parser-combinators/blob/master/lib/parser_combinators.rb) as a starting point, we wrote our own `Parser` class with the following minimal rules:

```ruby
class Parser
  include ParserCombinators

  def root
    alt(zero, tru, fals)
  end

  def zero
    str('0') { Zero }
  end

  def tru
    str('true') { True }
  end

  def fals
    str('false') { False }
  end
end
```

We then went on to add support for a slightly more complicated term: `succ t` which can contain any _other_ term as its argument. We began with [a failing test](https://github.com/computationclub/parser-combinators/blob/master/spec/parser_spec.rb#L146-L148), detailing our desired outcome:

```ruby
Succ.new(Zero)
```

And then added the rules to parse it:

```ruby
class Parser
  def root
    alt(zero, tru, fals, succ)
  end

  def succ
    seq(str('succ '), ref(:root)) { |node| Succ.new(node.last) }
  end
end
```

As the `node` yielded to us for the term `succ 0` would be the following Ruby array:

```ruby
[:seq, [:str, 'succ '], Zero]
```

We simply take the `last` element of this array as the inner term we want to wrap in a `Succ`.

We then decided to relax the whitespace requirement so that we could also parse expressions such as `succ   0` by extracting a separate `whitespace` rule:

```ruby
class Parser
  def succ
    seq(str('succ'), whitespace, ref(:root)) { |node| Succ.new(node.last) }
  end

  def whitespace
    rep(str(' '), 1)
  end
end
```

We initially ignored [Chris](https://github.com/tuzz)' pleas to abbreviate this to `ws` but later succumbed to defining an alias for `whitespace` called `_`.

With the liberal application of copy-paste technology, we had similar support for `pred` and `iszero` and then decided to do a Computation Club first: a little refactoring.

Specifically, we decided to introduce a brand new combinator just for this function call-like terms:

```ruby
class Parser
  def function_call(name, klass)
    seq(str(name), whitespace, ref(:root)) { |node| klass.new(node.last) }
  end
end
```

This meant we could express `succ`, `pred` and `iszero` more tersely:

```ruby
class Parser
  def succ
    function_call('succ', Succ)
  end

  def pred
    function_call('pred', Pred)
  end

  def iszero
    function_call('iszero', IsZero)
  end
end
```

You can find our code in [our `parser-combinators` repository](https://github.com/computationclub/parser-combinators).

## Thanks

Thanks to [Charlie](https://github.com/charlieegan3) for organising the meeting, to Geckoboard and [Leo](https://github.com/leocassarani) for hosting and providing beverages, to [James](https://github.com/jcoglan) for the huge amount of preparation and leading the meeting and to [Laura](https://github.com/lsrus) for volunteering the organise the next meeting.