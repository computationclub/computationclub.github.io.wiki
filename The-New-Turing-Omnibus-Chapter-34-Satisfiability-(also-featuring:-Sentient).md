![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/everyone-1.jpg)

## Preamble

We welcomed lots of new faces to the club and struggled to make space for the
20+ people who showed up. We distributed multi-coloured copies of the
[notes](https://docs.google.com/document/d/1ZgHZgZe6MsAPzgCIPEJVJEdTMVccdl0YDi2gCEyW1dw).
After an incredibly efficient round of everyone's names, we were ready to begin.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/everyone-2.jpg)

## Setting the scene

We began by talking through the Big Picture. Chris explained that there are
hard problems that we don't have efficient algorithms to solve. One way of
solving these problems is by turning them into a boolean satisifiability problem
and solving that instead. Chris has been building a programming language that
compiles down to SAT.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/tom-and-chris.jpg)

This meeting is about two things:

1) The chapter, which is about the boolean satisfiability problem

2) Sentient, which is the programming language Chris has been building

> Q: Can you convert any problem into SAT?


> A: Probably not – the types of problem you can convert into SAT are decision
problems. These are problems where you're looking for a yes / no answer.
However, SAT is a little bit unique in that it does something constructive. It
answers the question and it also tells you how it arrived at that answer.

## What even is a SAT?

Before diving into the language itself, we thought it would be useful to
understand what the satisfiability problem is. We wrote up the first example in
the book and talked about it using the whiteboard.

> Add image here

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/cnf.jpg)

Chris explained that a satisfiability problem is a boolean formula made up of
some variables. These variables are ORed together and they are arranged into
clauses that are ANDed together. This is called a 'product of sums'.

The goal is to find a set of true / false assignments for these variables that
make the formula true.

> Q: Can any boolean expression be turned into this form?


> A: Yes. That's a good point. A product of sums is quite a strict form. If you
want to use anything richer, you have to figure out how to turn it into this
structure.

We talked through the assignment of `x1, x2, x3, x4 = true, true, true, true`
which does not satisfy the formula and `x1, x2, x3, x4 = false, true, true, true`
which does.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/graph-colouring.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/graph-colouring-2.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/reduction.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/subset-sum.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/subset-sum-source.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/three-colour.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/three-colour-source.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/execution-model.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/stack.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/stack-2.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/arithmetic.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/exercise.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/exercise-solution.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-03-15/dimacs.jpg)
