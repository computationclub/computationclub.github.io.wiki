# Preamble

We began this unusually well-attended meeting by welcoming new members to the group.

# The Chapter

Tom showed [a visualisation](https://jsfiddle.net/k8s23294/5/embedded/result/) that Paul, Kevin and he had made of the [chaotic behaviour](https://en.wikipedia.org/wiki/Logistic_map#Chaos_and_the_logistic_map) of the [logistic map](https://en.wikipedia.org/wiki/Logistic_map).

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