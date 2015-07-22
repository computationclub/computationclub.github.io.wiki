![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-07-21/leo.jpg)

## Preamble

We began by reading through some of [Murray’s commits](https://github.com/computationclub/jack-compiler/pull/2/commits), paying particular attention to those which highlighted discrepancies between the book’s advice and the actual behaviour of the reference compiler. (For example: [the book says `push constant 1; neg` but the compiler does `push constant 0; not`](https://github.com/computationclub/jack-compiler/commit/d07d2e2a2296c22f741ed38b4c54a6b8b57ca38d); [the book says add address and index, but the compiler adds index and address](https://github.com/computationclub/jack-compiler/commit/06701c57fda14868ee530b757199b387f49bfc4b); [the book says to set up `that` before calculating the value in an array assignment, but the compiler calculates the value first and stores it temporarily](https://github.com/computationclub/jack-compiler/commit/02abbc2861425693832c6f77d9f9e7c2b63107c2).) The general feeling was that it would’ve taken less work to write a “correct” compiler if we’d been given tests for the _behaviour_ of its emitted code (cf. the [`vm-translator` tests](https://github.com/computationclub/vm-translator/blob/master/spec/unit/code_writer_spec.rb)) instead of having to make it match the output of the reference compiler.

Suitably overawed by the magnitude of Murray’s achievement, we agreed to merge his commits into the `compilation-engine` branch and then land the whole compilation engine onto `master`.

## Exercises

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-07-21/whiteboard.jpg)

## Asides

* We noticed that some of our copies of the book say “Nand to Tetris Companion” on their cover, while others don’t. Perhaps a measure to placate angry readers who expected the book to ever mention Tetris?

* Kevin mentioned that the link on page 278, http://www.idc.ac.il/tecs, is out of date; the book’s web site is at http://www.nand2tetris.org/ now.

* Kevin also noticed that the book’s [downloadable source code](http://www.nand2tetris.org/software/nand2tetris-open-source-2.5.7.zip) does not appear to include the source of their Jack compiler.

* Leo has started using a [nice new colour scheme](http://chriskempson.github.io/base16/#tomorrow).

## Thanks

Thanks to Leo and Geckoboard for hosting, and thanks to Murray’s heroic efforts for finally propelling us beyond Chapter 11.
