![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/intro.jpg)

Recap - where even are we? We've looked at typing rules for arith +
bools, which was very boring, having only two types. We haven't
implemented that yet, so this is our first type checker impl meeting,
looking at lambda calc + bools.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/group.jpg)

## Mobbing a type checker

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/mudge-driving.jpg)

[debate about the number of permissible assertions per test]

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/mudge-laugh.jpg)

Leo: This is NOT London TDD Club

[all: it kinda is tho]

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/mudge-headache.jpg)

At this point I gave up taking notes and decided to let the code speak for itself.

[Here is the implementation we ended up with.](https://github.com/computationclub/simple-types/blob/3b84e785aebd25da8eb756476d27465102b3e145/lib/simple_types.rb)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/mudge-pointing.jpg)

## Showing and telling the type checker

### Mudge

* [An implementation in Rust of the `arith` syntax and evaluation rules](https://github.com/mudge/tapl/tree/master/chapter-4)
* [An implementation in Rust of the `tyarith` syntax, evaluation and typing rules](https://github.com/mudge/tapl/tree/master/chapter-8)
* [An implementation in Rust of the `simplebool` syntax and evaluation rules](https://github.com/mudge/tapl/tree/master/chapter-10)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/mudge-eval.jpg)

Writing a parser was fun! I went back and [did it for arith](https://github.com/mudge/tapl/blob/master/chapter-4/src/parser.rs) and it was really helpful, much nicer than doing tedious macros to construct terms.

Hard part was string manipulation where in ruby you've got a bunch of lovely stuff like StringScanner, in rust it's not so easy.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/mudge-typeerror.jpg)

Wrote a type checker for arith - it has errors and everything that'll tell you what your problem is, assuming your problem is that your statement is badly typed.

Didn't have time for the lambda calc parser, so constructed lambda terms with macros. I really wanted to do a parser cos then you could point to exactly where the type errors are.

[Leo heckles re muts and boxes]

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/mudge-rust.jpg)

[Mudge shows us the [ELDRITCH HORRORS](https://github.com/mudge/tapl/blob/master/chapter-10/src/lib.rs) underlying the macros]

### Tuzz

[github.com/tuzz/lambda](https://github.com/tuzz/lambda)

I've focused only on the pure lambda calc and building out the bits and pieces - lexers, parsers etc.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/tuzz-lexer.jpg)

Tom: so where we had different data type for different nodes, you've got an abstract node type for all AST nodes?

Tuzz: yes. Dunno if I'd do it that way again.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/tuzz-tests.jpg)

I've got a debruijn-ifying process that transforms a tree, giving you a new tree with all the debruijn indices set. Also I've got a name-assigning process that generates unique names given a debruijn-indexed tree.

Spent a bit of time on a printer that doesn't produce unnecessary parentheses, so it's aware of the precedence and conventions of the grammar.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/tuzz-graph.jpg)

Oh yeah, and a type checker! Which I wrote last night.

### Dmitry

[A Kotlin implementation of the simply typed lambda calculus typechecker](https://github.com/dkandalov/katas/blob/master/kotlin/src/katas/kotlin/tapl/chapter9.kt#L191)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/dmitry.jpg)

Didn't do a parser (this book is about types after all :)), constructed AST manually (with help of functions and operator overloading; no macro-things!!).

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/dmitry-hastype.jpg)

Used [extension functions](https://kotlinlang.org/docs/reference/extensions.html) to make the tests more readable (in particular an `aka` helper to have a human-readable representation of the term being tested).

### Richard

* [A Python interpreter for inference rules](https://github.com/richardcooper/inference)
* [Using that interpreter to implement the `simplebool` syntax and typing rules](https://github.com/richardcooper/tapl/blob/master/tapl/chapter_09_simply_typed_lambda_calculus.py)
* Jupyter notebooks which use that implementation: [chapter 9](https://nbviewer.jupyter.org/github/richardcooper/tapl/blob/master/09%20-%20Simply%20Typed%20Lambda%20Calculus.ipynb) and [chapter 10](https://nbviewer.jupyter.org/github/richardcooper/tapl/blob/master/10%20-%20An%20Implementation%20of%20Simple%20Types.ipynb).

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/rich-premises.jpg)

So I've not written the checker directly, I've been writing a python engine for inference rules, so basically a badly-written 10% of prolog.

It iterates over all of the rules it can find, attempting to unify the term being checked with all of the premises.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/rich-tvar.jpg)

To use the inference engine you define a rules class, with two things: syntax terms and rules.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/rich-board.jpg)

Syntax terms drive a recursive descent parser. Then you define rules with their (optionally recursive) premises.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/rich-jupyter.jpg)

Then I've been using this output in jupyter notebooks to render the derivation trees.

[gasps of awe at enormous yet beautiful html table derivation trees]

Jupyter notebooks are really cool for annotating code with thoughts and context as you go.

### Leo

* [A simply typed lambda calculus typechecker in Haskell](https://github.com/leocassarani/types-and-programming-languages/blob/621e5e602cae477b1ff466a7f9c6f3c0cb0d62f8/09-simply-typed-lambda-calculus/TypeCheck.hs)
* [A QuickCheck generator for well-typed lambda calculus terms](https://github.com/leocassarani/types-and-programming-languages/blob/621e5e602cae477b1ff466a7f9c6f3c0cb0d62f8/09-simply-typed-lambda-calculus/Generator.hs)
* [A verification of progress + preservation](https://github.com/leocassarani/types-and-programming-languages/blob/621e5e602cae477b1ff466a7f9c6f3c0cb0d62f8/09-simply-typed-lambda-calculus/Tests.hs)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/leo-haskell.jpg)

So I ported my stuff over from the untyped lambda calc. I sprinkled the syntax liberally with `do` notation and agonised over it greatly - I think I have the tersest type checker possible in haskell.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/leo-tif.jpg)

I wanted to prove properties of the checker, so headed for quickcheck.  But to do this I need to be able to generate random terms. Will come back!

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/leo-gen.jpg)

Tests I wrote were to check safety, which == progress + preservation, simply expressed in quickcheck.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/leo-paper.jpg)

So, I need to generate well-typed lambda calc terms, and found a handy paper [LINK] that described how to do so.

First I generate a random type.

Then I feed that to a term generator, with an empty typing context, and it returns a random term of that type!

[oohs from audience]

The way this works is tricky - e.g. if I need a bool, I've got options:

true / false / if x then bool else bool / app returning bool

Use weightings for the different options to generate an interesting spread of terms.

The interesting thing from the paper was: if my goal is a random application that contains a boolean, it's easy to achieve this if you throw away the argument to the LH abstraction. So to avoid this I did [TRICK THAT I DIDN'T FOLLOW WELL ENOUGH TO RESTATE HERE].

The literature works!

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/leo-quickcheck.jpg)

[DEMO OF QUICKCHECK INCONTROVERTIBLY PROVING THINGS]

### Chris Z

[[https://github.com/zetter/tapl/tree/master/10_typed_lambda_calculus]]

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/zetter.jpg)

I reused the AST structure I'd previously used to represent the language, but not any code - I took debruijn indices as read since they'd been done.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/zetter-pattern-match.jpg)

Elixir works well because of being able to both pattern on the type of term to decide what function to call, and to then pattern match on the attributes of the term in the function body to decide what to do.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/zetter-pointing.jpg)

I got to use the "pin" operator (`^`) in elixir for the first time [in one of the function bodies](https://github.com/zetter/tapl/blob/47a6774c5687f3a56529ff947e543d6089338e18/10_typed_lambda_calculus/lambda_calculus.ex#L32) - usually you're assigning values when pattern matching, but this lets you pick up a previously-assigned value.

### Simon

[A Prolog implementation of a simply typed lambda calculus typechecker](https://github.com/urbanautomaton/tapl/blob/master/ch_10/src/type_check.pl)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/simon-grammar.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/simon-parser.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/simon-typing-rules.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/simon-evaluation.jpg)

[unintelligible mumbling]

### James

[A Ruby implementation of inference rules, with typing rules for the simply typed lambda calculus](https://github.com/jcoglan/infer)

So I've done similar to Rich & Tom, implementing inference rules not in Prolog.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/james-grammar.jpg)

You define syntax rules and then a set of inference rules.

I was most concerned with the belongs-to relation that was sort of extrinsically defined, so I ended up defining a new set of inference rules to define what that actually meant, rather than magicking it in from nowhere.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-05-23/james-derivation.jpg)

I spent a bunch of time writing a derivation printer [pages of imposing formatting code on screen]

I also let rule systems be extended, so I can build bools on top of the pure lambda, nats on top of that, etc and so forth.

I wasn't able to prevent this issue with variable shadowing - if you append the same name to the typing context more than once, you can prove things that aren't true, and I don't know how to prevent that.

Tom: the book's solution is to say you alpha-convert terms to avoid this rather than dealing with it any other way.

## Mudgerospective

How was the mobbing?

Leo: really rapid, too fast perhaps? We kinda barrelled through it.

Tom: Is the implementation pulling its weight? Is it worth it, or just treading water?

Everyone: yeah, basically. It forces us to try to comprehend stuff, and has spawned a bunch of interesting side conversations and topics.

Leo: like, I read academic literature and everything, and it did what I wanted.

Tuzz: what about the Bletchley meeting eh.

All: WHAT OF IT

[VOTE OF THANKS TO RICH FOR ORGANISING]

Next organiser then, eh?

Tuzz: Oh go on then

All: THANKS BE TO BRITISH COMPUTER SCIENTIST CHRISTOPHER PATUZZO

Is it interstitial now? Who even knows. TBD.

Tuzz: This one was quite technical but also restful - we should plough on and have a break when we feel we need one

[General assent]