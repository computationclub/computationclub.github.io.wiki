![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/everyone.jpg)

## The Chapter

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/bread.jpg)

Leo volunteered to shepherd this meeting and we began by discussing the applications of error-correcting codes using the example from the book of communications with spacecraft.

We discussed the constraints of the problem and how that might affect any potential solutions:

* We only want to send a message once as re-sending can take a huge amount of time;
* With that in mind, we need to not only be able to detect errors but correct them;
* We want to tolerate interference anywhere in the message (e.g. cosmic radiation flipping random bits)

Leo then began by explaining the [Hadamard matrix](https://en.wikipedia.org/wiki/Hadamard_matrix) and how to build successive matrices from previous ones using the [Cartesian product](https://en.wikipedia.org/wiki/Cartesian_product):

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/cartesian-product.jpg)

Leo then related the Hadamard matrix to our problem as it is particularly well-suited for generating a language of code words for use in error correction.

Intuitively, we want each word in our language to be as distinct as possible so that we can easily identify them even if they are corrupted.

e.g. If our code words were like so:

```
000001 = 0
000010 = 1
```

Then if we receive the message `100000` then we can't easily identify the original word.

However, if our code words were like so:

```
000000 = 0
111111 = 1
``` 

Then our message `100000` is much more likely to be `0` than it is `1` due to the number of errors in the message.

Designing such a language is actually quite difficult but the Hadamard matrix is ideal for such a task as each of its rows differ from one another as much as possible.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/error-correction.jpg)

To better explore how successive Hadamard matrices change (and see the differences between rows), Leo demonstrated [his browser-based visualisation](http://leocassarani.github.io/error-correcting-codes/):

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/hadamard.jpg)

We then used the H<sub>3</sub> Hadamard matrix to pick a message (the number 5) and flip one bit and attempt to recover it.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/leo-pointing-at-things.jpg)

Using the [Hamming distance](https://en.wikipedia.org/wiki/Hamming_distance), we counted the number of errors between our corrupted message and each row to determine the correct code:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/hadamard-matrix.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/scoring.jpg)

We discussed the relationship between the size of the matrix and how many errors various Hadamard matrices can tolerate (as beyond a certain point there will be multiple possible words with the same likelihood):

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/maximum-error.jpg)

With this understood, we attempted the first problem given in the chapter which was to generate a matrix for 6-bit words. We couldn't use the Hadamard matrix to do this as they generate words that are powers of 2 so we took to the whiteboard instead:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/six-bits-wrong.jpg)

Joel's proposed a solution and wagered that there were no further words:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/six-bits-right.jpg)

In order to test this, we decided to write a program in Ruby to solve the problem for us. James proposed a way for us to do this:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/james.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/solution-tree.jpg)

An early version of our Ruby program to generate solutions for the 6-bit problem:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/detecting-strings.jpg)

## Show & Tell

* Leo's [visualisation of the Hadamard matrix](http://leocassarani.github.io/error-correcting-codes/)
* Leo's [Reed-Muller encoder/decoder](https://github.com/leocassarani/error-correcting-codes)
* Leo's [noisy](https://github.com/leocassarani/noisy): "a command-line utility that injects a customisable amount of random noise into a stream of bytes coming from standard input"
  ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/noisy.jpg)
  ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/leo-noisy.jpg)
* James' [noise-proxy](https://github.com/jcoglan/noise_proxy): "a TCP proxy with configurable noise in both directions"
  ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/james-noise-proxy.jpg)
* Kevin's [noisy_proxy](https://github.com/Ryman/new-turing-omnibus/tree/ecc/12%20-%20Error%20Correcting%20Codes/noisy_proxy)
* Tom's implementation of Hadamard matrices in Ruby
  ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/tom.jpg)

```ruby
>> matrix = hadamard_one = [[1, 1], [1, -1]]
=> [
     [1,  1],
     [1, -1]
   ]

>> matrix = matrix.map { |row| row.map { |cell| hadamard_one.map { |one_row| one_row.map { |one_cell| one_cell * cell } } } }.flat_map { |row| row.transpose.map(&:flatten) }
=> [
     [1,  1,  1,  1],
     [1, -1,  1, -1],
     [1,  1, -1, -1],
     [1, -1, -1,  1]
   ]

>> matrix = matrix.map { |row| row.map { |cell| hadamard_one.map { |one_row| one_row.map { |one_cell| one_cell * cell } } } }.flat_map { |row| row.transpose.map(&:flatten) }
=> [
     [1,  1,  1,  1,  1,  1,  1,  1],
     [1, -1,  1, -1,  1, -1,  1, -1],
     [1,  1, -1, -1,  1,  1, -1, -1],
     [1, -1, -1,  1,  1, -1, -1,  1],
     [1,  1,  1,  1, -1, -1, -1, -1],
     [1, -1,  1, -1, -1,  1, -1,  1],
     [1,  1, -1, -1, -1, -1,  1,  1],
     [1, -1, -1,  1, -1,  1,  1, -1]
   ]

>> matrix = matrix.map { |row| row.map { |cell| hadamard_one.map { |one_row| one_row.map { |one_cell| one_cell * cell } } } }.flat_map { |row| row.transpose.map(&:flatten) }
=> [
     [1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1],
     [1, -1,  1, -1,  1, -1,  1, -1,  1, -1,  1, -1,  1, -1,  1, -1],
     [1,  1, -1, -1,  1,  1, -1, -1,  1,  1, -1, -1,  1,  1, -1, -1],
     [1, -1, -1,  1,  1, -1, -1,  1,  1, -1, -1,  1,  1, -1, -1,  1],
     [1,  1,  1,  1, -1, -1, -1, -1,  1,  1,  1,  1, -1, -1, -1, -1],
     [1, -1,  1, -1, -1,  1, -1,  1,  1, -1,  1, -1, -1,  1, -1,  1],
     [1,  1, -1, -1, -1, -1,  1,  1,  1,  1, -1, -1, -1, -1,  1,  1],
     [1, -1, -1,  1, -1,  1,  1, -1,  1, -1, -1,  1, -1,  1,  1, -1],
     [1,  1,  1,  1,  1,  1,  1,  1, -1, -1, -1, -1, -1, -1, -1, -1],
     [1, -1,  1, -1,  1, -1,  1, -1, -1,  1, -1,  1, -1,  1, -1,  1],
     [1,  1, -1, -1,  1,  1, -1, -1, -1, -1,  1,  1, -1, -1,  1,  1],
     [1, -1, -1,  1,  1, -1, -1,  1, -1,  1,  1, -1, -1,  1,  1, -1],
     [1,  1,  1,  1, -1, -1, -1, -1, -1, -1, -1, -1,  1,  1,  1,  1],
     [1, -1,  1, -1, -1,  1, -1,  1, -1,  1, -1,  1,  1, -1,  1, -1],
     [1,  1, -1, -1, -1, -1,  1,  1, -1, -1,  1,  1,  1,  1, -1, -1],
     [1, -1, -1,  1, -1,  1,  1, -1, -1,  1,  1, -1,  1, -1, -1,  1]
   ]
```

## Thanks

Thanks to Leo and Geckoboard for both hosting and shepherding the meeting, to everyone who brought snacks and to James C, Tom and Kevin for the software they wrote before the meeting.