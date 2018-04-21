Introductions are shared and Paul takes us through the preamble with Leo
offering guidance on the location of fire exits.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-17/to-the-left.jpg)

## What do we want to talk about?

Reminders are made of how distracting (in a bad way) the book had been
in the previous meeting and that we had decided to follow the [Elm
Architecture section of the official guide to
Elm](https://guide.elm-lang.org/architecture/) which was roughly
equivalent day 2.

We narrowly escape a new significant distraction as Paul shares his vim
configuration (and accompanying computer) with Leo for the purposes of
live coding and in doing so reveals
[minpac](https://github.com/k-takata/minpac) as the latest vim plugin
manager for the discerning vimist (as recommended by Drew Neil).

Those who have worked through this section suggest that most of the key
ideas around inputs are introduced in the first case and so we may skip
some of these but broadly we want to work through the section. 

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-17/to-the-right.jpg)

## Getting started

**Leo:** What's the difference between `program` and `beginnerProgram`

We looked at the docs and could see program has more parameters but were
not left much more the wiser.

## Model 

We covered the concept of a `model` which is the persistent state that
is stored through the lifetime of an Elm app. Mark highlighted that the
close of relation to Redux (where this would be a `store`). This is
typically data rather than behaviour (in contrast to Rails'
ActiveRecord).

## Update

We started with an aside about type signatures reminded ourselves that
functions were all curried in Elm and so the type definition ```update :
Msg -> Model -> Model```, says that `update` takes a `Msg` parameter and
returns a function which takes a `Model` parameter which then returns a
`Model`.

**Nicky:** Is the type definition required?

**Leo:** It is implied but not required _[we tried taking it out and
everything worked fine]_

Ally wondered why it was included at all if it wasn't required. Joel
reflected that it was helpful for documenting your intent and enabled
better error messages when you didn't match that intent.

The `update` function takes something which has happened (`Msg`), and
the current state (`Model`) and returns the new state (`Model`).

## View

The `view` function uses a DSL for generating HTML.

**Ally:** This is quite similar to react with it's nested lists of
elements.

**Paul:** The author's talk about this giving you the full power of elm
in templates.

**Mark:** I buy this, it was weird to start with but actually it’s nice
to be able to just write code. The cost is that it takes you away from
paradigm you are already familiar with.

This lead to another aside about type signatures because the view
function has the signature ```Model -> Html Msg``` and Mark asked what
this meant.

**Leo:** This says mean all the `onClick` calls in the view code return
`Msg`.

We tried out replacing messages with strings and it changed the type
signature. We tried replacing some with strings and it failed to compile
(because they all have to return the same type).

## Button exercise

We added a reset button to the counter example and found it a relatively
satisfying loop of adding the button, and then seeing the errors that
this generated and fixing these up by adding a `Msg` type, and adding a
case to update.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-17/counter.jpg)





![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-17/speedy-elm.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-17/hello-computation-club.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-17/gecko-innovation.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-17/elm-architecture.jpg)


![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2018-04-17/computers.jpg)

