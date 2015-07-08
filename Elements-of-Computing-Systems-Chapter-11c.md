![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-07-07/group.jpg)

## Exercises

We began the meeting by recapping where we left off [[last time|Elements of Computing Systems Chapter 11b]]—outputting VM code from our new `CompilationEngine`—and discussing how we should proceed. We were stuck trying to output code for the following Jack expression:

```
do Output.printInt(1 + (2 * 3));
```

Which should result in the following VM code:

```
push constant 1
push constant 2
push constant 3
call Math.multiply 2
add
call Output.printInt 1
```

Until now, we had been outputting VM code for each token but now we had to build up some sort of parse tree so that we could approximate the [reverse Polish notation](https://en.wikipedia.org/wiki/Reverse_Polish_notation) of the VM code.

We debated whether to build a parse tree data structure and then use that to emit VM code or to modify our existing `CompilationEngine` to emit VM code but use the Ruby call stack itself as the parse tree. As it initially seemed that creating a parse tree would be the more valuable learning exercise of the two options, we proceeded to extract a new `ExpressionParser` class so that we could test this in isolation.

We began by attempting to parse expressions containing only numbers, e.g. `1`, by creating separate classes, all with an `emit` method that orchestrate our existing `VMWriter` to produce the correct VM code:

* [Add Expression Parser that parses numbers](https://github.com/computationclub/jack-compiler/commit/5cbd19b6087bbdb3ac55a7295c21255616183875)

With that base case done, we now passed the `SymbolTable` to `emit` to handle variables such as `a`:

* [Parse variables](https://github.com/computationclub/jack-compiler/commit/f149a7adfbce9c26655589ae6f0f4da874d32665)

Following the `codeWrite(exp)` pseudocode from the book, we implemented binary expressions such as `1 + 2` by doing the following:

1. Emit the left-hand expression;
2. Emit the right-hand expression;
3. Emit the operation.

* [Parse binary expressions](https://github.com/computationclub/jack-compiler/commit/2a5de46fca7f02418ce5b9fd828b85e913a6e568)

Then to check the binary expression handling could work with nested expressions, we added support for parentheses so we could parse things like `1 + (2 + 3)`:

* [Parse expressions with parentheses](https://github.com/computationclub/jack-compiler/commit/19ab95f98d6974c4fdd4a1a4307954151be727e8)

Then unary operations such as `~a` and `-5`:

* [Parse unary operations](https://github.com/computationclub/jack-compiler/commit/02662a9dad8299e9c6610915a4eaf300ce278907)

Keywords such as `true` and `false` (but ignoring `this` for the time being):

* [Parse basic keywords](https://github.com/computationclub/jack-compiler/commit/d5084d77d951235abd40b708084e07cd3810d791)

Deal with the special arithmetic case of multiplication which is handled by a function call:

* [Parse multiplications](https://github.com/computationclub/jack-compiler/commit/4f64a705be7083ba9d1d6268a37de0581b0f713b)

At this point, we had run out of time and quite a few members of the group were frustrated by our approach and lack of progress. In choosing to build up a parse tree using a new `ExpressionParser`, we ended up re-implementing a lot of the code in the existing `CompilationEngine`. Another warning sign being that we—once again—struggled with advancing the tokenizer at the appropriate time.

Having spent three meetings on this chapter, we discussed whether there was any value in continuing, particularly if it was jading attendees. We agreed that it had been useful to at least start emitting VM code but that we were strangely lead astray by the [[previous chapter|Elements of Computing Systems Chapter 10]]'s exercise to first produce an intermediate XML format for our Jack programs.

We had hoped that this would lead naturally into our current exercises (as previous chapters had done) but it seems to have needlessly duplicated effort. We wondered whether our use of [Builder](https://github.com/jimweirich/builder) had made us couple XML generation too tightly with our parser and whether we weren't following the book's authors' original intentions with this chapter.

Though there was some dismay at abandoning the exercise, we agreed to push onto Chapter 12 in our next meeting but encouraged others to forge ahead in their own time. There was talk again of implementing a Jack parser using tooling such as [Parslet](http://kschiess.github.io/parslet/) or [Treetop](http://treetop.rubyforge.org/) or even transforming our XML output into VM code.

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-07-07/mudge.jpg)

## Asides

* When first implementing the `Number` class, we tried using a [`Struct`](http://ruby-doc.org/core-2.2.0/Struct.html) with no values but this raises an `ArgumentError`. Tom mentioned that he'd hit this problem in [his book](http://computationbook.com/) but that someone had written to tell him that it is possible to create "nullary" `Struct`s by passing `nil` instead:

```ruby
Struct.new
# ArgumentError: wrong number of arguments (0 for 1+)
Struct.new(nil)
#=> #<Class:0xdecafbad>
```

* James dazzled us with [Ruby's flip-flop operator](http://nithinbekal.com/posts/ruby-flip-flop/):

```ruby
1.upto(10).each do |i|
  puts i if (i == 2) .. (i == 6)
end
# 2
# 3
# 4
# 5
# 6
```

Some of us were particularly intrigued by how this worked (e.g. how often are the predicates evaluated) so we tried this:

```ruby
def flip
  puts "flip?"
  3
end

def flop
  puts "flop?"
  6
end

1.upto(5).each { |i| puts i if (i == flip) .. (i == flop) }
# flip?
# flip?
# flip?
# flop?
# 3
# flop?
# 4
# flop?
# 5
```

This showed us how Ruby must be keeping track of the truthiness of the first predicate in some hidden internal state  until the second predicate becomes true.

Apparently there is a proposal to remove this from the language but Kevin dug out [someone legitimately using it](https://bugs.ruby-lang.org/issues/5400#note-3).

# Thanks

Thanks once again to Leo and Geckoboard for hosting and providing much needed sustenance during the meetings.