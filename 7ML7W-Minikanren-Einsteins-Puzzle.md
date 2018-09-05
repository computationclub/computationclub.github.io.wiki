Following our [last meeting about Minikanren](https://github.com/computationclub/computationclub.github.io/wiki/7ML7W-Minikanren-Days-1-3), we decided we wanted to explore it some more through a more practical meeting. We decided to mob program a solution to [Einstein's Puzzle](https://web.stanford.edu/~laurik/fsmbook/examples/Einstein%27sPuzzle.html) (sometimes called the [Zebra Puzzle](https://en.wikipedia.org/wiki/Zebra_Puzzle)) together:

> Let us assume that there are five houses of different colors next to each other on the same road. In each house lives a man of a different nationality. Every man has his favorite drink, his favorite brand of cigarettes, and keeps pets of a particular kind.
> 
> * The Englishman lives in the red house.
> * The Swede keeps dogs.
> * The Dane drinks tea.
> * The green house is just to the left of the white one.
> * The owner of the green house drinks coffee.
> * The Pall Mall smoker keeps birds.
> * The owner of the yellow house smokes Dunhills.
> * The man in the center house drinks milk.
> * The Norwegian lives in the first house.
> * The Blend smoker has a neighbor who keeps cats.
> * The man who smokes Blue Masters drinks bier.
> * The man who keeps horses lives next to the Dunhill smoker.
> * The German smokes Prince.
> * The Norwegian lives next to the blue house.
> * The Blend smoker has a neighbor who drinks water.
> 
> The question to be answered is: Who keeps fish?

```clojure
(ns einstein.core
  (:refer-clojure :exclude [==])
  (:use clojure.core.logic
        clojure.core.logic.pldb))

(db-rel lefto a b)
(db-rel coloro c)
(db-rel positiono p)

(def facts
  (db
    [lefto :first :second]
    [lefto :second :third]
    [coloro :red]
    [coloro :blue]
    [coloro :green]
    [positiono :first]
    [positiono :second]
    [positiono :third]))

(defn righto [a b]
  (lefto b a))

(defn house-coloro [house color]
  (all
    (coloro color)
    (positiono house)
    (conde
      [(== house :first) (== color :red)]
      [(fresh [red-house]
              (lefto red-house house)
              (house-coloro red-house :red)
              (== color :blue))])))
```

```clojure
(defne righto [x y l]
  ([_ _ [x y . ?r]])
  ([_ _ [_ . ?r]] (righto x y ?r)))

(defn nexto [x y l]
  (conde
    ((righto x y l))
    ((righto y x l))))

; Green house has a dog
; Blue house has a parrot next door

(defn tuzzo [hs]
  (all
    (fresh [a b c]
      (== [[:red a] b c] hs))
    (fresh [a b]
      (righto [:red a] [:blue b] hs))
    (fresh [a]
      (membero [:green a] hs))
    (fresh [a]
      (membero [:green :dog] hs))
    (fresh [a b]
      (nexto [:blue a] [b :parrot] hs))))
```

* https://www.youtube.com/watch?v=1rDVz_Fb6HQ&amp;vl=en
* https://web.stanford.edu/~laurik/fsmbook/examples/Einstein%27sPuzzle.html
* https://github.com/swannodette/logic-tutorial
* https://rosettacode.org/wiki/Zebra_puzzle