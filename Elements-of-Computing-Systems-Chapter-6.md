![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-02-24/group.jpg)

## Preamble

After the hard-won success of [[last meeting|Elements of Computing Systems Chapter 5b]], we recapped the progress we'd made with our finished `Computer` and briefly mentioned a [pull request to extract a `Decoder` chip](https://github.com/computationclub/nand2tetris/pull/2) before cracking on with Chapter 6. As there were some frustrations last meeting, we discussed whether splitting into smaller teams would avoid some of the tension in the group. As there were only around seven of us, we decided to try the problems together but be mindful of past issues. We particularly stressed the importance of each agreeing whether to write the simplest possible thing to make progress (deferring refactoring to the end) or to refactor as we go. We opted for the former approach and ploughed on with Chapter 6.

## Exercises

Tom walked us through his [`hack-assembler` project](https://github.com/computationclub/hack-assembler/) and we decided to use it to test drive our solution to the exercises. With Leo at the keyboard, we worked our way through Tom's test cases, trying to be as conservative as possible in our approach and avoid getting side-tracked with refactoring:

1. [Initial `Parser#has_more_commands?` implementation](https://github.com/computationclub/hack-assembler/commit/d6fe9f02ad1845c4af3bad981001f0fc23f23fe4)
2. [Initial `Parser#advance` implementation](https://github.com/computationclub/hack-assembler/commit/5ed0fe07bd1c7241036b18c914c74ca68cc9b2c5)
3. [Enhancements to `Parser#advance` and `Parser#has_more_commands?` to support interleaved comments](https://github.com/computationclub/hack-assembler/commit/faac877c29db1b2b3245c5817ac208e63166c183)
4. [`Parser#command_type` implementation](https://github.com/computationclub/hack-assembler/commit/7880294568057a56ecdcf6f4653c3624ca253783)
5. [`Parser#symbol` implementation](https://github.com/computationclub/hack-assembler/commit/5ee8d4585e27f58742f4c710f55a415a4557af7a)
6. [`Parser#dest` implementation](https://github.com/computationclub/hack-assembler/commit/e7f2377ba9f0ba1de71d9677c3eab196dc34617b)
7. [`Parser#comp` implementation](https://github.com/computationclub/hack-assembler/commit/022ff1fb4ac865fd2525793b6fe136b5f150edf9) (as a particularly nifty one-liner that drew groans from some members of the group)
8. [`Parser#jump` implementation](https://github.com/computationclub/hack-assembler/commit/dd2e7287a55b79ba7aae97089aa6129f32de6e9c)
9. [`Code` implementation](https://github.com/computationclub/hack-assembler/commit/787386f7d164a2cf24329af49f141c42bc65fb2b)
10. [`bin/assembler` implementation](https://github.com/computationclub/hack-assembler/commit/61936df812ccf5e5b1b2129ea48dafde176188d8)
11. [`SymbolTable` implementation](https://github.com/computationclub/hack-assembler/commit/3643b1b7a1da7fa34e453024f0f632e6e3c74b33)
12. [Full two-pass assembler implementation](https://github.com/computationclub/hack-assembler/commit/a0cbde8acfce6bf4706f5b6e964c35ac7ab474d6)

During the exercises, there was an interesting aside: we added a private `attr_reader` to the `Parser` like so:

```ruby
class Parser
  private
 
  attr_reader :lines
end
```

Tom mentioned that this actually raises a warning when running Ruby with warnings enabled (`warning: private attribute?`). As a workaround, you actually have to use `private` like so:

```ruby
class Parser
  attr_reader :lines
  private :lines
end
```

We managed to complete all the exercises and only ran over by a few minutes. For comparison, Tom then ran through his different solutions to the exercises and the varying performance of each. He has since posted [more information about the different approaches](https://groups.google.com/d/msgid/london-computation-club/BA8528B7-1250-4C42-88BE-2641737FEBAC%40codon.com) to the mailing list but curiously the fastest implementation remains the one we wrote together.

We agreed to meet again in three weeks to discuss Chapter 7 with Leo and Geckoboard graciously offering to host once more.

## Thanks

Thanks to Geckoboard for hosting the meeting, Leo for driving and Tom for the [`hack-assembler` project](https://github.com/computationclub/hack-assembler/).