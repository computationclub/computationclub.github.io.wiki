## The Big Picture

As [[mentioned in the introduction of the book|Types and Programming Languages Chapter 1 Introduction]], we wish to check the run-time behaviour of a program _without evaluating it_ in order to quickly spot potential bad behaviours. By introducing types into our language, we can express rules about those types (not entirely dissimilar to the evaluation rules we've seen in previous chapters) and check them statically before evaluating a program.

If we can prove that every well-typed term is either a value or can be evaluated a single step (*"progress"*) and that evaluating a well-typed term also results in a well-typed term (*"preservation"*) then we can confident that our program will not get stuck (*"safety"*).

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/mudge.jpg)

> [@mudge][] takes a knee (prodigious amounts of hummus not pictured).

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/adam.jpg)

> [@mrageh][] gives an example of a badly-typed expression and leads a discussion of programs that _will_ evaluate but won't type check (Simon Peyton-Jones' "The Region of Abysmal Pain").

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/simon.jpg)

> [@urbanautomaton][] takes to the board.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/simon-book.jpg)

> [@urbanautomaton][] consults the book.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/james.jpg)

> [@jcoglan][] takes to the board.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/leo-bool.jpg)

> [@leocassarani][] discusses adding more typing rules to handle edge cases.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/hastype.jpg)

> [@tomstuart][] takes to the board.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/progress-preservation.jpg)

> [@tomstuart][] discusses progress and preservation.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/preservation.jpg)

> [@tomstuart][] discusses safety.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/well-typed-leo.jpg)

> [@leocassarani][] works through the derivation of a well-typed term.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/badly-typed-leo.jpg)

> [@leocassarani][] works through the derivation of a badly typed term.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/shortcut.jpg)

> [@tomstuart][] talks about the stronger claim of preservation with our arithmetic language.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/final-board.jpg)

> The final state of the whiteboard.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/graffiti.jpg)

> A little trolling.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/wheeling.jpg)

> Innovative new ways of moving circular tables are discovered by [@tuzz][] and [@jcoglan][].

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-04-25/pub.jpg)

> Cheersy cheers!

## Thanks

Thanks to Leo and Geckoboard for hosting, to all those who contributed snacks and to Abeer for organising the meeting (and last week's Computation Pub).

[@mudge]: https://github.com/mudge
[@mrageh]: https://github.com/mrageh
[@tomstuart]: https://github.com/tomstuart
[@jcoglan]: https://github.com/jcoglan
[@urbanautomaton]: https://github.com/urbanautomaton
[@leocassarani]: https://github.com/leocassarani
[@tuzz]: https://github.com/tuzz