## Approximate Meeting Outline

* 5 minutes of collective helplessness in the absence of [@mudge]
* 1 minute of collective resolve to persevere nonetheless
* 20 mins on De Bruijn indices
* 5 mins of deciding to mob an implementation without worrying about renaming at all
* 1hr of successful mobbing
* 20 mins of show and tell

If anyone can remember what we spent the missing 9 minutes on, please update accordingly.

## De Bruijn Indices

## Mobbing

We decided (based on experiences of those who'd written an implementation before the meeting) that the most achievable goal would be to try a ruby implementation that used a conventional named representation of terms, but not worry about bound variable renaming to avoid capture. [@leocassarani] kindly volunteered to type, and proceeded to wow us with the joys of vim abbreviations to automatically turn `lambda` into `λ`.

We decided on a handful of basic test cases to exercise each of the evaluation rule schemas, while avoiding the naming problems we'd deliberately decided to skirt:

* **E-AppAbs** ([commit](https://github.com/computationclub/tapl-lambda-calculus/commit/c2a80e956a2cf94a81b6d5c9ae1f79512adc52f7)): (λx. x)(λx. x) -> (λx. x)

  For this rule we required an application of two values (i.e. lambda-abstractions), so this was the simplest test case we could construct. It required us to begin implementing substitution, in the first iteration simply matching on variable names.

* **E-App2** ([commit](https://github.com/computationclub/tapl-lambda-calculus/commit/1d76c80a2cf24a5594b7bd88ca798cd2e1831097)): (λx. x) ((λx. x) (λz. (λx. x) z)) -> (λx. x) (λz. (λx. x) z)

  Not much to say here - now that the RHS of the application isn't a value, per the evaluation rule we just eval'd the RHS and returned a new application with the result. Our existing substitution logic was sufficient for this to work.

* **E-App1** ([commit](https://github.com/computationclub/tapl-lambda-calculus/commit/94691a643b909af956d179979d9748070b5de7c6)): ((λx. x) (λx. x)) (λz. z) -> (λx. x) (λz. z)

  Now, having constructed an example where the LHS was an application, we eval'd the LHS and returned a new application using the result.

* **Expanding substitution** ([code](https://github.com/computationclub/tapl-lambda-calculus/commit/94691a643b909af956d179979d9748070b5de7c6#diff-bbd2b11d7e5f9673fd335af3775f69abR52)): (λx. (λy. x y))(λz. z) -> λy. (λz. z) y

  So far our examples had only required implementing substitution for variables, so we wrote an example that required substitution in both an abstraction and an application.

* **Playing around** ([commit](https://github.com/computationclub/tapl-lambda-calculus/commit/bb7e2a546fa37105d771a80092b154425addfe08))

  We wanted to try some more examples, so we implemented a "fully evaluate" method and started to plug in some of the boolean examples from Chapter 5.

I think we also tried some breaking examples that our absence of name-handling couldn't cope with, but we didn't commit them and I can't remember what they were. They were probably really good, though.

## Show and tell

The implementations:

* [@jcoglan]'s Haskell implementations:
  - using [variable renaming](https://github.com/jcoglan/tapl/tree/master/05-untyped-lambda-calculus)
  - using [nameless representation of terms](https://github.com/jcoglan/tapl/tree/master/06-nameless-representation-of-terms)

  James demo'd his Haskell implementation, and showed us how, once you've implemented [beta reduction](https://github.com/jcoglan/tapl/blob/master/05-untyped-lambda-calculus/Lambda.hs#L79-L91), it's very easy to [vary the evaluation strategy](https://github.com/jcoglan/tapl/blob/master/05-untyped-lambda-calculus/Eval.hs#L13-L37), since the sole computation rule (E-AppAbs) is shared by all evaluation strategies.

* [@leocassarani]'s [Haskell implementation](https://github.com/leocassarani/types-and-programming-languages/tree/master/07-lambda-calculus)

  Leo demo'd *his* Haskell implementation, contrasting his renaming strategy with James's - James [cycled through the alphabet](https://github.com/jcoglan/tapl/blob/master/05-untyped-lambda-calculus/Lambda.hs#L63-L65) to pick new variable names, while Leo [renamed using primes](https://github.com/leocassarani/types-and-programming-languages/blob/master/07-lambda-calculus/Lambda.hs#L73-L76), e.g. `[a, a', a'', ...]`.

* [@zetter]'s [Elixir implementation](https://github.com/zetter/tapl/tree/master/7_lambda_calculus)

  We were running short of time so Chris didn't show us his implementation on screen, but said it was a relatively direct translation to Elixir of the book's implementation (but with `much_ImprovedNamingconventions`).

* [@tomstuart]'s [Ruby implementation](https://github.com/tomstuart/hoas) using higher order abstract syntax

  Finally, Tom showed us his ruby implementation using higher order abstract syntax, which, to the degree that I followed it, involves using metalanguage features (in this case, Ruby lambdas) to represent the object language's binding and scope rules, removing the need to model these explicitly.

  [something about alpha equivalence of terms here]

  [@leocassarani]: https://github.com/leocassarani
  [@jcoglan]: https://github.com/jcoglan
  [@zetter]: https://github.com/zetter
  [@tomstuart]: https://github.com/tomstuart
  [@mudge]: https://github.com/mudge
