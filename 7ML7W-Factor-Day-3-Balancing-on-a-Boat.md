After some eleventh hour logistical changes, we all gathered in the Altmetric office with poorly poured drinks, some topic-appropriate Snax® and more than one loaf of bread per attendee.

We decided to follow [@h-lame]'s suggested meeting plan and kicked off by looking at Factor's object system.

## Tuples

```factor
TUPLE: cart-item name price quantity ;
```

Upon our first encounter with tuples, we had a brief discussion of the concept of "tuples" in other languages such as [Python tuples](https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences) where it typically describes a positional data structure: that is, a data structure without named "fields" but with elements identified only by their position. Factor's "tuples" seemed much closer to records like those [we saw in TAPL](https://github.com/computationclub/computationclub.github.io/wiki/Types-and-Programming-Languages-Chapter-11-Simple-Extensions) or [`Struct` in Ruby](http://ruby-doc.org/core-2.2.0/Struct.html). We heard rumour that this was similar to [Common Lisp's Object System](https://en.wikipedia.org/wiki/Common_Lisp_Object_System) but no-one knew if this was true or not.

Those of us who had attempted to follow along with the code samples in the chapter remarked that the code does not work out of the box and requires some extra shenanigans with vocabularies. In particular, we discussed how the curious accessor syntax for fields (e.g. `>>foo` for writing and `foo>>` for reading) are only available if we `USE` the `accessors` vocabulary. What's more, this hints at vocabularies being able to generate words dynamically: previously, we'd thought of vocabularies as static collections of words much like a module or a library but `accessors` will automatically generate words based on our declared tuple types.

We breezed through the three ways of constructing a tuple:

* `new`: initializing an empty tuple with all its fields set to `f` (Factor's false)

```factor
IN: scratchpad cart-item new

--- Data stack:
T{ cart-item f f f f }
```

(As as aside, we noticed that tuples always have an extra first field set to `f`.)

* the hilariously-named `boa` constructor (get it?)

```factor
IN: scratchpad "Alice" 5.99 300 cart-item boa

--- Data stack:
T{ cart-item f "Alice" 5.99 300 }
```

(We discussed the order of arguments here: `boa` stands for "by order of arguments" so it was curious that `cart-item` is the _last_ on the stack. We convinced ourselves this made sense because the last argument is really the _top_ of the stack but then that means that the other arguments on the stack are in _reverse_ order. We tried not to think about this too much.)

* the `T{ }` syntax for initializing tuples with specific, named fields populated (much like [Python's keyword arguments](https://docs.python.org/2/tutorial/controlflow.html#keyword-arguments))

```factor
IN: scratchpad T{ cart-item { price 5.99 } }

--- Data stack:
T{ cart-item f f 5.99 f }
```

Happy that all of this made sense, we decided to skip the rather involved checkout example in the chapter and get right to the fun bit: implementing [FizzBuzz](http://wiki.c2.com/?FizzBuzzTest) in Factor.

## FizzBuzz

We decided to uphold the club's longheld tradition of test-driving our first implementation of FizzBuzz and did the required `.factor-roots` shenanigans so that we could write unit tests.

We decided to design our solution as a word `fizzbuzz` which, given a number, returns either "Fizz", "Buzz", "FizzBuzz" or the original number as specified in the original problem.

We began with the simplest test case:

```factor
USING: tools.test example.fizzbuzz ;
IN: example.fizzbuzz.tests

{ 1 } [ 1 fizzbuzz ] unit-test
```

And wrote just enough code to make the test pass:

```factor
USING: kernel ;
IN: example.fizzbuzz

: fizzbuzz ( number -- result ) 1 ;
```

*But lo!* This did not work because Factor (correctly) picked us up on the fact that the stack effect of `fizzbuzz` is meant to consume the number on the stack and it does not. Nae bother, we quickly fixed this:

```factor
USING: kernel ;
IN: example.fizzbuzz
: fizzbuzz ( number -- result ) drop 1 ;
```

*Success!*

Onto the next test case:

```factor
{ "Fizz" } [ 3 fizzbuzz ] unit-test
```

To make this work, we introduced our first conditional, a `when`, which would switch based on whether `number` mod 3 is 0 or not:

```factor
: fizzbuzz ( number -- result ) dup 3 mod 0 = [ drop "Fizz" ] when ;
```

Note that we have do some stack manipulation here:

1. We need to `dup` the `number` as `mod` will _consume_ it and we need to keep a copy around in case we need to return it;
2. Because we have the extra copy of `number`, we need to explicitly `drop` it if we're returning `"Fizz"`

Next up: Buzz!

```factor
{ "Buzz" } [ 5 fizzbuzz ] unit-test
```

Now we can expand our `when` into an `if` using the same technique:

```factor
: fizzbuzz ( number -- result )
  dup 3 mod 0 =
  [ drop "Fizz" ]
  [
    dup 5 mod 0 =
    [ drop "Buzz" ]
    when
  ]
  if ;
```

Finally, FizzBuzz!

```factor
{ "FizzBuzz" } [ 15 fizzbuzz ] unit-test
```

Heck, let's nest some more conditionals!

```factor
: fizzbuzz ( number -- result )
  dup 15 mod 0 =
  [ drop "FizzBuzz" ]
  [
    dup 3 mod 0 =
    [ drop "Fizz" ]
    [
      dup 5 mod 0 =
      [ drop "Buzz" ]
      when
    ]
    if
  ]
  if ;
```

Success! Let's see if we can complete the full problem with this implementation:

```factor
IN: scratchpad 100 [1,b] [ fizzbuzz ] map

--- Data stack:
{ 1 2 "Fizz" 4 "Buzz" "Fizz" 7 8 "Fizz" "Buzz" 11 "Fizz" 13 14...
```

🎉

  * "Concatenative" version aka ChrizzTuzz
    * Defining a pipeline of words that consume a `str` and a `number` and leave a `str`
    * Defining `fizz`
    * Defining `buzz`
    * Defining `neither`
    * Pipelining them all together
  * The book's "concatenative" version with `mult?` and `when-mult`
* Thoughts on Factor and the book so far
* Retrospective
* Thanks

  [@h-lame]: https://github.com/h-lame