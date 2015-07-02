![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-06-30/paul.jpg)

## Exercises

We began the meeting by picking off where we were [[last time|Elements of Computing Systems Chapter 11]]: completing the `SymbolTable` implementation and using it to decorate our XML output with the context necessary for eventual VM code output.

We decided to use [a test](https://github.com/computationclub/jack-compiler/blob/781233a57be404f5d20b1974866a5d4492c3f306/spec/unit/symbol_table_spec.rb#L6-L20) to drive out the missing `start_subroutine` method on our `SymbolTable`: eschewing the book's advice to use two hash tables and instead opting for some [good, old-fashioned state mutation](https://github.com/computationclub/jack-compiler/blob/781233a57be404f5d20b1974866a5d4492c3f306/lib/symbol_table.rb#L18):

* [Implement `SymbolTable#start_subroutine`](https://github.com/computationclub/jack-compiler/commit/781233a57be404f5d20b1974866a5d4492c3f306);

With that complete, we could now go through the XML generating `Parser` and add attributes to each identifier with their type, kind and index:

* [Add symbol table information to all XML identifier nodes](https://github.com/computationclub/jack-compiler/commit/94fce1a72e15de86d75fd315c48c769351d3cc4e).

This concluded our adventures with XML and we began the process of converting our XML output to VM code by implementing the book's suggested `VMWriter` API:

* [Implement `VMWriter`](https://github.com/computationclub/jack-compiler/commit/17a3cfae5a80354efdb1a5ee236989bd147f58a3).

We then began a new Compilation Engine, combining our existing `Tokenizer` and `VMWriter` to actually compile Jack programs into VM code:

* [WIP Compilation Engine](https://github.com/computationclub/jack-compiler/commit/cef8b63fef6001390c1f2f3599efa2d0f6f8812f)

## Aside

There were quite a few entertaining asides this meeting:

* Tom showed how Ruby's [`Enumerable#count`](http://ruby-doc.org/core-2.2.2/Enumerable.html#method-i-count) can take an item as an argument for specific counting occurrences;

* Paul relished using Ruby's rather odd heredoc syntax in a method call:

```ruby
some_function(<<XML, <<YML, <<EOF)
<root/>
XML
foo:
  bar
YML
A really long string
EOF
```

* Both Chris and Leo pointed out that [`&` repeats the last substitution in Vim](http://vimdoc.sourceforge.net/htmldoc/change.html#&);

* They also pointed out that [`;` repeats the last motion using `t` or `f`](http://vimdoc.sourceforge.net/htmldoc/motion.html#;).

## Thanks

Thanks to Leo & Paul and Geckoboard for typing and hosting respectively.
