In this meeting we discussed the first half of Types and Programming Languages chapter 15, up to the end of section 15.4 (i.e. the top of page 193).

## Table of Contents

* [Tom's update](#toms-update)
* [The Chapter](#the-chapter)

## Tom's update

Before the meeting, [@tomstuart] sent the following update to the [club mailing list](https://groups.google.com/group/london-computation-club):

> Hi Computation Club,
> 
> These emails are meant to arrive on a Monday, aren’t they? Sorry.
> 
> As Paul’s message said last week, we’re currently trying to read the first half of Types and Programming Languages chapter 15, up to the end of section 15.4 (i.e. the top of page 193). That will give us loads of subtyping-related stuff to discuss, and hopefully leave us ready to tackle the rest of the chapter, which is all about how to incorporate subtyping into some of the extensions we’ve built in recent chapters.
> 
> I wanted to incept a few small ideas between now and the next meeting (22nd August) so that they could ferment over the weekend and turn your brain into a glorious risen loaf of understanding:
> 
> --
> 
> 1. Intuitively, subtyping is all about substitutability. Why is “records with the fields ‘name’ and ‘age’” a subtype of “records with the field ‘name’”? Because, if something in your program (e.g. a function) expects a record with a field called ‘name’ in a particular place, it’s always safe to give it a record with fields called ‘name’ and ‘age’ instead — that’s an acceptable substitute. This is a little bit counterintuitive because “the subtype is bigger”, but it makes sense when you think about it, and is likely to ultimately agree with other intuitions you have about subtypes in your favourite languages.
> 
> --
> 
> 2. You’re probably familiar with subclassing from object-oriented programming languages, but subclassing and subtyping are different ideas. In a Java program, for example, you might have a class called “Widget”; therefore, because this class exists and can be instantiated, we can also talk about the type “instances of the Widget class”, which is a description of a particular kind of value that might appear when the program runs. Likewise if “Widget” is a subclass of the class “Product”, that usually means that “instances of the Widget class” is a subtype of “instances of the Product class” as a consequence of the way instances of subclasses behave. But just because these ideas often appear together doesn’t mean they’re not separate.
> 
> (The confusion is compounded by the fact that we usually just write “Widget” instead of the longwinded “instances of the Widget class” when it’s clear from context that we’re talking about the type rather than the class itself. I’m about to do that right now.)
> 
> --
> 
> 3. A good candidate for the most interesting and/or confusing bit of what we’re reading is subtyping for function types (the S-Arrow rule). The underlying issue here is: what does substitutability look like for functions? If something in your program expects a function of type Integer → Integer in a particular place, what types of functions can you safely provide instead?
> 
> Let’s think about the function’s argument type first. Since the program is expecting a function of type Integer → Integer, it’s liable to call that function with any argument that can be treated as an Integer, which includes values of subtypes of Integer (e.g. Fixnum or Bignum). So an appropriate substitute function must be able to cope with any Integer, but it’s fine if it’s also able to accept values of a supertype (e.g. Numeric). For example, a function of type Numeric → Integer would be a safe substitute, because you can still call it with any Integer.
> 
> What about the result type? Since the program is expecting a function of type Integer → Integer, it’s liable to use its result in ways that assume it’s an Integer. So an appropriate substitute function must return a result that can be treated as an Integer, which means it’s fine if it returns values of a subtype (e.g. Fixnum or Bignum). For example, a function of type Integer → Fixnum would be a safe substitute, because you can still use its return values in any place where an Integer is expected.
> 
> By putting these together, we can see that e.g. a function of type Numeric → Fixnum would be a suitable substitute wherever a function of type Integer → Integer is expected, because it can cope with all possible inputs and produces only acceptable outputs (hints of Postel’s law here). As the chapter explains, this is called being contravariant in the argument type (“contra” = “against”) and covariant in the result type (“co” = “with”) because of the way the argument and result types of the subtype can safely be supertypes and subtypes of the original function’s argument/result respectively.
> 
> Confusing but interesting! Something to discuss more clearly in the meeting?
> 
> --
> 
> That’s it. Happy reading. See you next week.
> 
> Cheers,  
> -Tom

  [@tomstuart]: https://github.com/tomstuart


## The Chapter

### Subtypes
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-08-22/sets.jpg)

We grappled with what it means to be a subtype and the set of types with the help of a ~~Venn~~ Euler diagram.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-08-22/subtypes.jpg)

We talked about how the book says that the subtype relationship is *not* anti-symmetric (after `S-RcdPerm` is introduced on p184). This means that there isn't a partial ordering so you cannot construct a tree of subtypes.

### Deriving using new subtyping rules

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-08-22/derivation.jpg)

We went through exercise 15.2.1 together. Applying the transitivity rule (`S-TRANS`) is difficult because you need to think of a helpful intermediate step (`U`) to use.

### Subtyping functions

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-08-22/function_types_2a.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2017-08-22/function_types_2b.jpg)

We looked at examples examples of what functions can be considered subtypes. We used examples of higher-order functions (ones that take in a function as an argument) to help us understand the types of function that could be passed in without breaking.

