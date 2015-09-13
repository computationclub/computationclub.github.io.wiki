*Votes from the meeting are marked with one or more •.*

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-09-08/board.jpg)

## Papers

* • [Functional data structures](http://www.cambridge.org/gb/academic/subjects/computer-science/programming-languages-and-applied-logic/purely-functional-data-structures)
* [Soft typing](http://www.cs.rice.edu/CS/PLT/Publications/Scheme/pldi91-cf.ps.gz)
* ••• [10 papers every programmer should read at least twice](http://blog.fogus.me/2011/09/08/10-technical-papers-every-programmer-should-read-at-least-twice/)
  * Papers could be fun, but it might be annoying to have to vote again every 2 sessions on what to do next.  A list like this means we don't have to.  If this list doesn't seem good we could find another list, or come up with one ourselves based on all the other papers listed.
* [Simply Easy! - An Implementation of a Dependently Typed Lambda Calculus](http://strictlypositive.org/Easy.pdf)
* [Propositions as types](http://homepages.inf.ed.ac.uk/wadler/papers/propositions-as-types/propositions-as-types.pdf)
* [Paxos](https://en.wikipedia.org/wiki/Paxos_(computer_science)) 
* [RAFT](https://raft.github.io/)
* Polymorphism in ML
* [Kanren](http://minikanren.org/) and [μKanren](http://webyrd.net/scheme-2013/papers/HemannMuKanren2013.pdf)
* [In Quest of a Pangram](http://www.leesallows.com/files/In%20Quest%20of%20a%20Pangram1.pdf)

## Books
* • [Functional programming pearls](http://www.amazon.co.uk/Programming-Pearls-ACM-Press-Bentley/dp/0201657880)
* •••••••• [The New Turing Omnibus](http://www.amazon.co.uk/New-Turing-Omnibus-A-Dewdney/dp/0805071660)
* ••• [10 Print Chr (205.5+Rnd(1)); : Goto 10](http://www.amazon.co.uk/10-Print-Chr-205-5-Rnd/dp/0262018462)
  * Less computationally intense than other suggestions as it's more about culture than computation.  Might lend itself to a much more traditional book-club format.
* [Hacker's Delight](http://www.hackersdelight.org/)
* •• [How to Design Programs](http://www.htdp.org/)
* •• [Physically based rendering](http://pbrt.org/)
  * Goes through concepts and theory behind photo-realistic rendering from the principles
    of how light fundamentally works.
  * Presented in a literate style which focuses on human comprehension, the entire book is source code for a sophisticated renderer.
  * Won the 2014 Academy Award for Scientific and Technical Achievement (due to industry adoption)
* [Think Complexity](http://www.greenteapress.com/complexity/)
* [The Art of Unix Programming](http://www.catb.org/esr/writings/taoup/)
* [The Haskell School of Music](http://haskell.cs.yale.edu/?post_type=publication&p=112)
* *••* [Types and Programming Languages](https://www.cis.upenn.edu/~bcpierce/tapl/)
* [Beej's guide to network programming](http://beej.us/guide/bgnet/)
* [Little Prover](https://mitpress.mit.edu/books/little-prover)
* [Reasoned Schemer](https://mitpress.mit.edu/books/reasoned-schemer)
* [Architecture of open source applications](http://aosabook.org/en/index.html)
  * "In these two books, the authors of four dozen open source applications explain how their software is structured, and why. What are each program's major components? How do they interact? And what did their builders learn during their development? In answering these questions, the contributors to these books provide unique insights into how they think."
   * 24 chapters including e.g. [Asterisk](http://aosabook.org/en/asterisk.html), [bash](http://aosabook.org/en/bash.html), [LLVM](http://aosabook.org/en/llvm.html), [sendmail](http://aosabook.org/en/sendmail.html), [nginx](http://aosabook.org/en/nginx.html), [git](http://aosabook.org/en/git.html).
  * Whole book available for free online in HTML under a Creative Commons license
* [Introduction to Algorithms](https://en.wikipedia.org/wiki/Introduction_to_Algorithms)
* [Mazes for Programmers](https://pragprog.com/book/jbmaze/mazes-for-programmers) [not mentioned at meeting]

## Structured Challenges

* [Eudyptula](http://eudyptula-challenge.org/) - linux kernel challenges
* [Cryptopals](http://cryptopals.com/): the matasano crypto challenges

## Projects

* •• Write software to make something move
* Make something out of physical NAND gates
  * I was imagining building one of the main components from the first half of Nand2Tetris
  * The [Arithmetic Logic Unit](https://github.com/computationclub/nand2tetris/blob/master/projects/02/ALU.hdl) seems like a good candidate.
  * According to [this article](http://nand2tetris-questions-and-answers-forum.32033.n3.nabble.com/Why-we-like-abstraction-td1914023.html) you could make one out of ~460 NAND gates
  * I was imagining building it out of [7400 Quad 2-Input NAND gates](http://www.ti.com/product/sn7400) in a [DIP14 package](https://en.wikipedia.org/wiki/Dual_in-line_package) on [Stripboard](https://en.wikipedia.org/wiki/Stripboard)
  * However, it might also be fun to [layout](http://www.cadsoftusa.com/download-eagle/freeware/) and [manufacture](https://oshpark.com/) the circuit on a PCB
  * If we went for a PCB we could also contemplate smaller packages e.g. surface-mounted [SOIC](https://en.wikipedia.org/wiki/Small_Outline_Integrated_Circuit)
  * We could have push buttons and LEDs on the board and/or run test scripts (generating inputs and detecting outputs) using [GPIO] (https://en.wikipedia.org/wiki/General-purpose_input/output) pins on a [Raspberry Pi](https://www.raspberrypi.org/) or an [Arduino](https://www.arduino.cc/)
* ••• Declarative programming 
  - through self-enumerating programs ([In Quest of a Pangram](http://www.leesallows.com/files/In%20Quest%20of%20a%20Pangram1.pdf))
  - actually build something
  * I'd really like to understand more about declarative programming. It's radically different from anything I've done before and I genuinely think our discipline is going to head in this direction in years to come. The "paper" by Lee Sallows might be an interesting way to get into this. He talks about a word puzzle he worked on and how he built a machine to solve it. I've been working on this problem myself and have come to the conclusion that the best way to do this is through declarative programming technique. So far, all of the examples I've looked at in Prolog have been contrived and aren't the sort of thing I'd connect with. I'd rather take a problem of our own and see if we can solve it through declarative programming. Tom spoke about declarative programming at LRUG and now might be the time to answer his call to action. I think that one of the reasons declarative languages aren't popular is because they're not intuitive to use. This could be because the existing abstractions aren't very good. Can we do better?
* •••• Implement a protocol from its spec, e.g.
  * [IRC](https://tools.ietf.org/html/rfc2812)
  * [HTTP/1.1](http://www.w3.org/Protocols/rfc2616/rfc2616.html)
  * [HTTP/2](https://http2.github.io/)
  * [BitTorrent](https://wiki.theory.org/BitTorrentSpecification)
* [FPGA](https://en.wikipedia.org/wiki/Field-programmable_gate_array)'s