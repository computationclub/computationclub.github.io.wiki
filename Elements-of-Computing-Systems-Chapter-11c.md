![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-07-07/group.jpg)

## Exercises

* [Add Expression Parser that parses numbers](https://github.com/computationclub/jack-compiler/commit/5cbd19b6087bbdb3ac55a7295c21255616183875);
* [Parse variables](https://github.com/computationclub/jack-compiler/commit/f149a7adfbce9c26655589ae6f0f4da874d32665);
* [Parse binary expressions](https://github.com/computationclub/jack-compiler/commit/2a5de46fca7f02418ce5b9fd828b85e913a6e568);
* [Parse expressions with parentheses](https://github.com/computationclub/jack-compiler/commit/19ab95f98d6974c4fdd4a1a4307954151be727e8);
* [Parse unary operations](https://github.com/computationclub/jack-compiler/commit/02662a9dad8299e9c6610915a4eaf300ce278907);
* [Parse basic keywords](https://github.com/computationclub/jack-compiler/commit/d5084d77d951235abd40b708084e07cd3810d791);
* [Parse multiplications](https://github.com/computationclub/jack-compiler/commit/4f64a705be7083ba9d1d6268a37de0581b0f713b).

## Asides

* When first implementing the `Number` class, we tried using a [`Struct`](http://ruby-doc.org/core-2.2.0/Struct.html) with no values but this raises an `ArgumentError`. Tom mentioned that he'd hit this problem in [his book](http://computationbook.com/) but that someone had written to tell him that it is possible to create "nullary" Structs by passing `nil` instead:

```ruby
> Struct.new
ArgumentError: wrong number of arguments (0 for 1+)
> Struct.new(nil)
=> #<Class:0xdecafbad>
```

* James dazzled us with [Ruby's flip-flop operator](http://nithinbekal.com/posts/ruby-flip-flop/):

```ruby
1.upto(10).each do |i|
  puts i if (i == 2) .. (i == 6)
end
#=> 2
#=> 3
#=> 4
#=> 5
#=> 6
```