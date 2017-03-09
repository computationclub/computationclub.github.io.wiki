![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-03-08/tom-at-a-distance.jpg)

## Syntax

```
t ::=
      x     // variable
      λx.t  // abstraction
      t t   // application
```

_Abstraction_ is analogous to a function _definition_:

```
function (n) { t }
λn. t
```

_Application_ is analogous to a function _call_:

```
(function (n) { t }(x))
(λn. t) x
```

### Precedence

```
s t u = (s t) u                    // application associates to the left
λx. λy. x y x = λx. (λy. ((x y) x) // abstraction bodies extend to the right
```

### Scope

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-03-08/free-and-bound.jpg)

`x` is _free_ when it is not bound by an enclosing abstraction on `x`, e.g.

```
x y
λy. x y
```

`x` is bound:

```
λx. x
λz. λx. λy. x (y z)
```

The first `x` is bound and the second is free:

```
(λx.x) x
```

A term with no free variables is _closed_ (also called a _combinator_):

```
id = λx.x
```

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-03-08/graph.jpg)

## Beta reduction

### Normal order strategy

> Under the normal order strategy, the leftmost, outermost reducible expression is always reduced first.

```
   id (id (λz. id z))
   ------------------
 → id (λz. id z)
   -------------
 → λz. id z
       ----
 → λz.z
```

### Call by name

> The call by name strategy is yet more restrictive, allowing no reductions inside abstractions.

```
   id (id (λz. id z))
   ------------------
 → id (λz. id z)
   -------------
 → λz. id z
```

### Call by value

> Most languages use a call by value strategy, in which only outermost reducible expressions are reduced and where a reducible expression is reduced only when its right-hand side has already been reduced to a value — a term that is finished computing and cannot be reduced any further.

```
   id (id (λz. id z))
      ---------------
 → id (λz. id z)
   -------------
 → λz. id z
```

## Church booleans

```
tru = λt. λf. t;
fls = λt. λf. f;
test = λl. λm. λn. l m n;
and = λb. λc. b c fls;
```

## Substitution

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-03-08/substitution.jpg)

### Variable capture

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-03-08/variable-capture.jpg)

## Thanks

Thanks to Leo and [Geckoboard](https://www.geckoboard.com/) for hosting and lending use of their bread knife. Thanks to all those who provided snacks, especially James for his homemade [Lambda Focaccia](https://www.instagram.com/p/BRW5DXbgXN9/?taken-by=jcoglan).
