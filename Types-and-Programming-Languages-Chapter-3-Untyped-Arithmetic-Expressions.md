# 3.2.3, page 27

> For each natural number _i_, define a set _S<sub>i</sub>_ as follows…

* [@tomstuart](https://github.com/tomstuart): Here’s a little Ruby interpretation of definition 3.2.3:

    ```ruby
    require 'set'

    terms = Set.new
    i = 0

    loop do
      puts "iteration #{i}"
      puts "terms = #{terms.entries}"

      gets # hit enter to continue

      terms =
        Set.new(['true', 'false', '0']) +

        terms.flat_map { |t|
          ["succ (#{t})", "pred (#{t})", "iszero (#{t})"]
        } +

        terms.flat_map { |t1|
          terms.flat_map { |t2|
            terms.flat_map { |t3|
              "if #{t1} then #{t2} else #{t3}"
            }
          }
        }

      i += 1
    end
    ```

    ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/tapl/ruby-terms-concretely.png)

    In which context, exercise 3.2.5 means “prove that this :point_up: program has the same output if you change line 12 to `terms +=`”.

# 3.5.8, page 38

> If `t` is in normal form, then `t` is a value.

* [@tomstuart](https://github.com/tomstuart): Notice that this is _only_ true because the language has booleans and nothing else, so it _happens_ to be impossible to “make a mistake” when you write a term.

    The condition in an `if … then … else …` term inevitably evaluates to a boolean because that’s the only kind of thing there is, so either E-IfTrue or E-IfFalse must eventually apply, and both rules dismantle the `if … then … else …` and replace it with a smaller expression.

    If the language supported other kinds of thing (e.g. numbers) then this wouldn’t be true any more: a badly-written `if … then … else …` term with a non-boolean condition doesn’t have an evaluation rule, so it’s in normal form, but it _isn’t_ a value.

# 3.5.12, page 39

> First, we choose some well-founded set _S_ and give a function _f_ mapping “machine states” (here, terms) into _S_.

* [@tomstuart](https://github.com/tomstuart): “well-founded set” means “you always run out of smaller elements” (see 2.2.10 on page 18).

    For example, the natural numbers are a well-founded set because zero is smaller than every other natural number. (An example of a non–well-founded set is the integers, because there is no smallest integer: -1 is smaller than 0, but -2 is even smaller, -3 is smaller again, and so on.)

    The termination proof assumes you realise that a) the size of a term is a natural number, and b) the natural numbers are well founded. In other words: if you can prove that evaluation always reduces the size of a term, then evaluation must eventually finish because the size can’t go below zero.