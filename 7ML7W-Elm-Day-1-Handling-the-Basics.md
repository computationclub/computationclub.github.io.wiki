![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-03/bread-slicing.jpg)

After a brief moment of panic involving our traditional club bread knife going missing, we kicked off our first meeting on the third language of our current book: Elm.

### The way forward

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-03/twiglets.jpg)

While tucking into topic-appropriate Twiglets, we began by discussing how we wanted to run the meeting given that we'd had success [previously](https://github.com/computationclub/computationclub.github.io/wiki/7ML7W-Factor-Day-3-Balancing-on-a-Boat) by concentrating on a particular aspect of the chapter rather than going through the whole thing. As we had no particular area on which to concentrate this time around (and as the first day of each language tends to be a more generic "let's get started"), we decided to go through the chapter collectively. Though he wasn't able to attend we kept [@h-lame's notes](https://github.com/h-lame/computationclub/blob/gh-pages/7ml7w/elm/day_1/notes.md) on the chapter close to hand for discussion.

### The chapter

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-03/group.jpg)

The chapter begins by describing Elm as "strongly influenced by the [ML language](https://en.wikipedia.org/wiki/ML_(programming_language)) family" and we wondered what that actually meant: what are the defining characteristics of an ML language? We looked to resident ML-enthusiast [@tomstuart] and contrasted Elm with languages such as Ruby, Perl and even JavaScript which have a more [C-like](https://en.wikipedia.org/wiki/C_(programming_language)) background. We discussed whether characteristics might include a strong type system and abstract data types or whether the focus on preventing run-time errors was somehow key but there was no clear consensus. Anecdotally, we heard about Elm evangelists being particularly proud of having no run-time errors in their production systems.

We took a brief moment to discuss a problem a lot of us had run into: the book uses Elm 0.15 but the current version of Elm is 0.18. What's worse is that Elm 0.16 introduced some [major changes to the language](https://github.com/elm-lang/elm-platform/blob/master/upgrade-docs/0.16.md) including features covered in detail by the book itself. We decided to stick with the book's use of 0.15 for now but acknowledged this may be problematic in future.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-03/try-elm.jpg)

As we didn't have someone driving a laptop at first, we attempted to use [Try Elm](http://elm-lang.org/try) and [Ellie](https://ellie-app.com/new) as an Elm REPL but, alas, both use a newer version of Elm and don't offer a way to switch versions.

Undetered, we ploughed on with the chapter.

Our first introduction to Elm is through its REPL and the venerable number 4. The book told us to expect the following:

```elm
> 4
4 : number
```

However, it didn't mention that there is a good 30 second pause between entering the number `4` and it responding. [@lazyatom] mentioned that, as he runs [Little Snitch](https://www.obdev.at/products/littlesnitch/index.html) on his laptop, he noticed Elm making a large number of network requests when he tried this himself. This fit with [@wjlroe]'s suggestion on Slack that Elm lazily downloads core libraries in the REPL as needed.

> Thank goodness we didn't try `5`!

After noting that using the string `"String"` as an example of a string might have been needlessly confusing...

```elm
> "String"
"String" : String
```

We discussed Elm's notion of "strong typing" with the example of concatenation, particularly in contrast to the typical behaviour in JavaScript.

e.g. in JavaScript:

```javascript
> 4 + "4"
'44'
```

And in Elm:

```elm
> 4 ++ "4"
-- TYPE MISMATCH --------------------------------------------- repl-temp-000.elm

The left argument of (++) is causing a type mismatch.

3|   4 ++ "4"
     ^
(++) is expecting the left argument to be a:

    appendable

But the left argument is:

    number
```

We discussed the quality of Elm's error messages and how it was an early proponent of good, human-readable error messages (with an obligatory mention of [Rust's](https://blog.rust-lang.org/2016/08/10/Shape-of-errors-to-come.html)).

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-03/the-type-nil.jpg)

[@tuzz]: https://github.com/tuzz
[@tomstuart]: https://github.com/tomstuart
[@lazyatom]: https://github.com/lazyatom
[@wjlroe]: https://github.com/wjlroe