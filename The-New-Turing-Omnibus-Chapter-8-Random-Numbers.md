# Preamble

We began this unusually well-attended meeting by welcoming new members to the group.

# The Chapter

We looked through Chapter 8 together, discussing each section as we came to it.

We talked a lot about the difference between “true” randomness and pseudorandomness. Joel remarked that he would previously have had no idea how to write a program to generate pseudorandom numbers, so even the simple linear congruential generator in the chapter was helpful to see.

Joel had also previously discovered (and mentioned on Slack) that both examples of the linear generator contain errors in their reported results. The book says that the output of the `k = 19, c = 51, m = 100, x = 25` generator is

```
25, 26, 45, 6, 47, …
```

but the actual output is

```
25, 26, 45, 6, 65, …
```

The period is still correctly given as 10.

It also says that the output of the `k = 19, c = 51, m = 101, x = 25` generator is

```
25, 21, 46, 16, 52, 29, 97, 76, 81, 75, 62, 17, 71, 87, 88, 6, 64, 55, 86, 69, 49, 73, 24, 2, 89, 76, …
```

but that’s wrong too; the actual output is

```
25, 21, 46, 16, 52, 29, 97, 76, 81, 75, 62, 17, 71, 87, 88, 6, 64, 55, 86, 69, 49, 73, 24, 2, 89, 25, …
```

and the period is 25, not 18 as stated.

We discussed the logistic formula in a bit of detail. Tom showed [a visualisation](https://jsfiddle.net/k8s23294/5/embedded/result/) that he, Paul and Kevin had made of its [chaotic behaviour](https://en.wikipedia.org/wiki/Logistic_map#Chaos_and_the_logistic_map).

We then talked about the idea of using computer programs as a way of measuring the randomness of a sequence. We easily convinced ourselves that any repeating sequence has zero randomness, because the ratio between the length of the sequence and the length of the program required to generate it tends to zero as the sequence gets longer. It took a little more discussion to convince ourselves that any other easily-computable sequence is also not random even if it doesn’t repeat, e.g. the sequence `1, 2, 3, 4, 5, …` or the digits of pi’s decimal expansion.

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-10-06/counting.jpg)

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-10-06/proof.jpg)

We had to finish punctually so didn’t have time to discuss the chapter further.

# Bonus material

After the meeting Kevin [emailed the list](https://groups.google.com/d/msg/london-computation-club/8KFjK6kixwM/BD4VpYajCQAJ) about another [cool visualisation of pseudo-randomness](http://ryman.github.io/new-turing-omnibus/8%20-%20Random%20Numbers/random_walks.html) he had built:

> The linear formula described on page 50, `x_next = (k * x + c) mod m`, is a poor generator for 'random' numbers. Their sequences have repeated loops which often appear quickly, usually with a (relatively) low period. It reminded me of an entropy visualization a friend described to me a while back.
>
> The simulation generates a load of `worms`, each with their own set of values for (k, m, c, x0) and uses their generated sequences to influence their movements. 
>
> Due to their short repeating sequences, the worms get stuck in loops which you can see as them moving in patterns. Their movement also (generally) tends towards the edge of the screen as their repeated loops don't have a balanced number of Left, Right, Down and Ups. I think this highlights the lack of a uniform distribution within the loops of the generated sequences.

On [Slack](http://computationclub-slack.herokuapp.com/), Matt also shared his Rust implementations of the [linear](https://github.com/eightbitraptor/computation-club/blob/master/random-numbers/src/linear_seq.rs) and [logistic](https://github.com/eightbitraptor/computation-club/blob/master/random-numbers/src/logistic_seq.rs) pseudorandom generators.

# Thanks

Thanks to Leo and Geckoboard for hosting, and to Paul, Kevin and Tom for their visualisations.