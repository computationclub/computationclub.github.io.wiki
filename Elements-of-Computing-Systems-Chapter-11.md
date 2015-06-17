## Preamble

We began the meeting by going over [Kevin](https://github.com/Ryman)'s pull requests to fix up issues with our VM translator (from [[Chapter 7|Elements of Computing Systems Chapter 7]]) and assembler (from [[Chapter 6|Elements of Computing Systems Chapter 6]]):

* [Stop inlining all the things](https://github.com/computationclub/vm-translator/pull/2): reduce the amount of duplicated assembly we generate so that we don't overflow;
* [Adjust assembler to allow compiling our VM output](https://github.com/computationclub/hack-assembler/pull/2): add support for the mnemonics our VM translator generates and add strict checking if the generated program is too large.

This resulted in a victorious moment when we all got to play a thrilling game of [Square Dance](https://github.com/computationclub/nand2tetris/tree/master/projects/09/Square) using [Leo's `hack-js` implementation](https://github.com/computationclub/hack-js). Once we were done with that, we moved onto Kevin's stellar work at completing the project from [[Chapter 10|Elements of Computing Systems Chapter 10]]:

* [Finish parser for Jack grammar](https://github.com/computationclub/jack-compiler/pull/1).

We discussed the [first commit](https://github.com/Ryman/jack-compiler/commit/199b8af9ed1a33e9d0834cae8666481b12c3cf59) in particular detail which reverts our `peek`-based approach (via a nifty [Enumerator](http://ruby-doc.org/core-2.2.0/Enumerator.html)) to follow the book's contract more closely. This was a welcome change as it seemed strange to rely on `peek` when the book makes no mention of such an API and was causing quite a few issues during implementation (where we had `peek`ed but forgot to `advance`).

## Exercises

With the above pull requests merged, we could now move onto Chapter 11's project which began with a new `SymbolTable` implementation in order to augment our glorious XML output before finally moving onto generating VM code.

We had quite a bit of back and forth about whether we should ditch the XML altogether (particularly as there didn't seem to be a natural mapping between the XML output and the VM code we will eventually be generating). At first, we attempted to extract an `XmlWriter` dependency that we could inject into the existing `Parser`—eventually hoping to inject a new `VMWriter`—but after some baffling errors from [`SimpleDelegator`](http://ruby-doc.org/stdlib-2.2.2/libdoc/delegate/rdoc/SimpleDelegator.html), we decided to drop this in favour of a wholly new `Parser` once we start to emit VM code. This way, we can keep our passing XML-based tests but not be held back by remaining compatible with [Builder](https://github.com/jimweirich/builder)'s API.

We ended up with part of the `SymbolTable` implemented in a [WIP commit](https://github.com/computationclub/jack-compiler/tree/wip-symbol-table). It is currently missing support for new subroutines but is being used to generate extra identifier information in the `Parser`.

## Aside

We had a brief detour looking into [Ruby's regular expression character properties](http://ruby-doc.org/core-2.1.1/Regexp.html#class-Regexp-label-Character+Properties) while investigating how GitHub diff XML documents in [GitHub Markup](https://github.com/github/markup/blob/4691aece7cb7649f6d19168455fa49957633ad7f/test/markup_test.rb#L14). This also lead us to discover that [Nokogiri takes a configuration block on initialize](https://github.com/github/markup/blob/4691aece7cb7649f6d19168455fa49957633ad7f/test/markup_test.rb#L21) to customise how comparison is done.

## Thanks

Thanks to Leo and Geckoboard for hosting and thanks to Kevin's extracurricular work which meant we could move on from Chapter 10.