As a club, we're interested in exploring all areas of computation and are currently reading the [New Turing Omnibus](http://www.amazon.co.uk/gp/product/0805071660/ref=as_li_tl?ie=UTF8&camp=1634&creative=19450&creativeASIN=0805071660&linkCode=as2&tag=computationclub-21) as a gateway to many topics in the field. To choose what we will discuss at our next meeting, we use this page to propose topics (perhaps [[from the book|New Turing Omnibus Chapters]] or from your own interests) on which we will then [vote](#voting).

If you have a proposal for a topic, please [add it below](#proposals). If your topic isn't chosen this time, it may well be picked next time. When adding a proposal, it would be helpful if you could use the [example format](#example-proposal).

### Voting

To cast your vote, please join our [Slack channel](http://computationclub-slack.herokuapp.com/) and use emoji reactions to vote in the `#votes` channel. Alternatively you can vote by sending an email to [our mailing list](https://groups.google.com/forum/#!forum/london-computation-club).

### Comments

If you have questions or comments about this process or any of the proposals, please speak to the relevant person on [Slack](http://computationclub-slack.herokuapp.com/). If this clarifies a proposal or changes it, please update this page.

## Proposals

**Chapter 5: Godel's Incompleteness Theorem**

Proposed by: Tom Close

- Why do you want the club to discuss this topic?

There was some [exciting work](http://www.nature.com/news/paradox-at-the-heart-of-mathematics-makes-physics-problem-unanswerable-1.18983?WT.mc_id=FBK_NatureNews) that was published the other week that applied similar ideas to demonstrate that a physical property was unknowable. The idea that something can be shown to be unknowable seems pretty counter-intuitive, so it would be interesting to get some understanding of what's going on.

- Are there any prerequisities to be aware of?

I haven't read the chapter as I don't have the book yet. Although the maths required to formally state the theorems is very technical, the ideas behind them can be expressed informally in a way that is accessible to everyone.

- Is there anything you could do to convince the group to pick this topic?

I'd be happy to put some notes together on this and lead the session. It should be both interesting and topical!

---

**Chapter 41: NP-Completeness**

Proposed by: Paul Mucur

- Why do you want the club to discuss this topic?

NP-completeness (and other classes of problems) have come up several times in group discussions (particularly in members' side-projects) and it might be good to explore the topic in some detail to increase our understanding. This chapter in particularly seems to relate to translating NP-complete problems into problems of satisfiability which Chris has mentioned in the past.

- Are there any prerequisites to be aware of?

It might be worth first understanding satisfiability and it is very likely that this chapter will be both dense and very heavy on theory.

- Is there anything you could do to convince the group to pick this topic?

If we're looking for something a bit more theoretical and to clear up our occasional confusion between NP-complete, NP-hard, etc.

---

**Chapter 34: Satisfiability**

Proposed by: Paul Mucur

- Why do you want the club to discuss this topic?

Mentioned in the NP-Completeness chapter as a potential prerequisite, it explores a topic that has come up in the past and looks like it combines both theory and a practical algorithm we could potentially implement.

- Are there any prerequisites to be aware of?

Like NP-completeness, this seems to be heavy on theory and a little predicate logic but the discussion of the Davis-Putnam algorithm might give us something practical to enhance our understanding.

- Is there anything you could do to convince the group to pick this topic?

As a lead up to NP-completeness, this might be a good balance between theory and practice.

---

**Chapter 44: Cellular Automata**

Proposed by: Paul Mucur

- Why do you want the club to discuss this topic?

We have an interactive cellular automaton on our homepage (and Tom covered them in [his book](http://computationbook.com/)) and many members seem familiar with the Game of Life but I've not implemented it myself and would be interested in exploring different algorithms (not necessarily given in the chapter) such as [Hashlife](https://en.wikipedia.org/wiki/Hashlife) and this would seem an important prerequisite.

- Are there any prerequisites to be aware of?

Not that I can see beyond reading pseudocode.

- Is there anything you could do to convince the group to pick this topic?

We might be able to implement a nifty Game of Life header for the club homepage.

[Addition by Murray Steele]
This chapter could also be a way of doing a different style of meeting.  Game of Life is the base problem used at [Code Retreats](http://coderetreat.org/) where over a day you implement a problem several times over, each time with a new constraint.  We could do something similar rather than our traditional "walk through the chapter" meeting.

---

**Sentient (related to Chapter 34: Satisfiability)**

Proposed by: Chris Patuzzo

- Why do you want the club to discuss this topic?

For those who don't know, I've been working on an experimental programming language that "compiles" into an instance of the Boolean Satisfiability Problem. I occasionally update the club on where this is at, but I'm aware this is usually lacking in context and comes across as inane ramblings on my part!

Therefore, I'd like to propose a structured meeting in which I will explain what I've been building in a practical, hands on session. We can go through what SAT is and how to represent problems in SAT. We could have a go at introducing an abstraction that unties us from the strict input a SAT solver expects and allows us to represent a problem in a (slightly) more convenient way.

Finally, we could look through some of the code I've written as you laugh at my JavaScript.

- Are there any prerequisites to be aware of?

You should be fluent in [Sentient Machine Code, Version 1.0](https://github.com/tuzz/sentient.js/blob/gh-pages/spec/sentient/compiler/level1Compiler/codeWriterSpec.js#L122-L139) before attending. (Not really!)

- Is there anything you could do to convince the group to pick this topic?

As mentioned, I'd put some kind of plan together with some exercises.

---

**The Hindley–Milner type system**

Proposed by: Tom Stuart

- Why do you want the club to discuss this topic?

Hindley–Milner is a very influential type system. In some sense it’s the simplest useful static type system for a functional language — it supports polymorphism without getting hopelessly complicated.

- Are there any prerequisites to be aware of?

It would be useful to be comfortable with functional programming, i.e. happy with the idea of first-class (and therefore higher-order) functions. Vague familiarity with language implementation details (e.g. abstract syntax trees) would help too.

- Is there anything you could do to convince the group to pick this topic?

If you’re interested in how type systems work in real programming languages, Hindley–Milner offers quite a lot of bang for the buck. I think a meeting would divide nicely between “let’s learn the theory” and “let’s mob-program an implementation”.

---

## Example proposal

> **(EXAMPLE PROPOSAL) Chapter 8: Random Numbers**
> 
> Proposed by: Chris Patuzzo
> 
> - Why do you want the club to discuss this topic?
> 
> I'm really interested in this topic and it's something I've always wondered about. How can a Computer generate random numbers when they're inherently deterministic.
>
> - Are there any prerequisites to be aware of?
>
> The chapter talks about Gödel's Incompleteness Theorem and some Complexity Theory. A background in those things might help. We might want to consider reading those chapters first.
>
> - Is there anything you could do to convince the group to pick this topic?
>
> I'd be willing to prepare an exercise for the group to work through and I'd try implementing a random number generator myself ahead of the meeting, for discussion.
