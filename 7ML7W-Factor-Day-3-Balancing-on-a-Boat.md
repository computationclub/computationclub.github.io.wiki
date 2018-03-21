* Tuples
  * Typically positional data structures but these more like records in TAPL?
  * Strangeness of the accessor words `>>foo` and `foo>>`
  * The various constructors:
    * `new`
    * `boa`
      * The order of arguments on the stack to `boa` are a little mind-bending
    * `T{ }` syntax for named fields
* FizzBuzz
  * Naïve implementation:
    * Returning a number directly
    * Returning "Fizz" with `when`
    * Returning "Buzz" with `if`
    * Returning "FizzBuzz" with a nested `if` and `when`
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