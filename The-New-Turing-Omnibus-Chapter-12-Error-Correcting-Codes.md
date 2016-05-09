![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/everyone.jpg)

## The Chapter

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/bread.jpg)

Leo explains the [Hadamard matrix](https://en.wikipedia.org/wiki/Hadamard_matrix) and how to build successive ones from H<sub>1</sub> using the [Cartesian product](https://en.wikipedia.org/wiki/Cartesian_product):

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/cartesian-product.jpg)

Leo explains why the Hadamard matrix is particularly well-suited for picking code words for use in error correction as each row has a large difference between all others:
 
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/error-correction.jpg)

Leo demonstrates [his browser-based visualisation of various Hadamard matrices](http://leocassarani.github.io/error-correcting-codes/):

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/hadamard.jpg)

We then used the H<sub>3</sub> Hadamard matrix to pick a message (the number 5) and flip one bit and attempt to recover it.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/leo-pointing-at-things.jpg)

We counted the number of errors between our corrupted message and each row to determine the correct code:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/hadamard-matrix.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/scoring.jpg)

Leo explaining how many errors various Hadamard matrices can tolerate:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/maximum-error.jpg)

Our attempt to generate a matrix for 6-bit words:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/six-bits-wrong.jpg)

Joel's proposed solution:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-05-03/six-bits-right.jpg)

James proposing a way to generate code words:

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
>> hadamard_one = [[1, 1], [1, -1]]
=> [[1, 1], [1, -1]]

>> matrix = hadamard_one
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