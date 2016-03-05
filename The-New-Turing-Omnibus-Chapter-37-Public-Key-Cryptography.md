## The Chapter

Murray kindly volunteered to shepherd this meeting so we began by discussing "The Big Picture" and talking through [his notes on the chapter](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/notes/public-key-cryptography.pdf).

We briefly discussed the history of cryptography prior to Public Key Cryptography; in particular, the use of [frequency analysis](https://en.wikipedia.org/wiki/Frequency_analysis) to break [substitution ciphers](https://en.wikipedia.org/wiki/Substitution_cipher), recommending [Simon Singh's "The Code Book"](http://simonsingh.net/books/the-code-book/) and the historic vulnerability of key exchange.

We then decided to tackle the first problem in the chapter, working through encrypting and decrypting the letter `S` with a given private key.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-02-02/encrypting.jpg)

We first derived a public key from the private key and values for `w` and `m` using the algorithm provided in the book. We then used only this public key to encrypt our message (the single letter `S` in ASCII).

We then decrypted this message using the private key but immediately hit a problem in the algorithm: how do we calculate the [modular multiplicative inverse](https://en.wikipedia.org/wiki/Modular_multiplicative_inverse) of `w` (for that is what `w^-1` represents)?

Thankfully, Tom knew an algorithm to derive this from `w` known as the [Extended Euclidean algorithm](https://en.wikipedia.org/wiki/Extended_Euclidean_algorithm) and so he heroically took to the whiteboard to work through it for our given value of `w`:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-02-02/extended-euclid.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-02-02/multiplicative-inverse.jpg)

(Note the look of distant triumph.)

With this in place, we could now perform the decryption algorithm and decode our ciphertext back into the letter `S`:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-02-02/decrypting.jpg)

This involved solving a particularly easy [subset-sum problem](https://en.wikipedia.org/wiki/Subset_sum_problem) and we discussed how the particular structure of our private key (as a sequence of numbers, each one greater than the sum of all preceding it) made this easy for us to calculate. This also gave us some intuition why this particular type of subset-sum problem was proven vulnerable to an attack.

With our text decrypted, we walked through the proof that explained how we were able to derive the plain text message using our private key in terms of our public key:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-02-02/proof.jpg)

## Show & Tell

[Chris demonstrated his subset-sum solver written in his programming language Sentient](http://tuzz.github.io/sentient.js/examples/subsetSum/). He discussed some of his design goals with [Sentient](https://github.com/tuzz/sentient.js) and his progress so far.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-02-02/sentient-subset-sum.jpg)

## Retrospective

* We raised concerns that this was a very maths-heavy chapter and that people got lost along the way;
* We suggested mixing up the chapters so that people don't get intimidated by the maths but also reiterated the importance of speaking out when stuck or confused;
* It was suggested that it would be nice if there was more collaboration outside the meetings but also discussed the trade-off that increased commitment put members off joining in the past.

## Thanks

Thanks to Leo and Geckoboard for hosting, Murray for shepherding, Tom for working through the Extended Euclidean algorithm on the whiteboard, Chris for his subset-sum solver and all those who contributed snacks.
