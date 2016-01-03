![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/panorama.jpg)

## Preamble

We opened the meeting by welcoming new members and were lead by Matthew Valentine-House.

## The Chapter

We began by agreeing on the "big picture" of the chapter: that computers enabled exploration of mathematical concepts, e.g. through automation and visualisation which were previously impractical. The example used in the chapter to demonstrate this is the [Mandelbrot set](https://en.wikipedia.org/wiki/Mandelbrot_set).

We began by taking the central algorithm given in the chapter, `z_n+1 = z_n^2 + c`, and understanding it using real numbers.
 
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/real-numbers.jpg)

*Matt working through the formula `z_n+1 = z_n^2 + c` using real numbers.*

We then introduced the concept of [complex numbers](https://en.wikipedia.org/wiki/Complex_number) and the [imaginary number](https://en.wikipedia.org/wiki/Imaginary_unit) *i*, touching on its [history](https://en.wikipedia.org/wiki/Complex_number#History).

In order to understand the algorithm, we discussed arithmetic with complex numbers, including an example of multiplication:
 
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/multiplication.jpg)

And more generally:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/general-multiplication.jpg)

Tom then showed how addition and multiplication can be modelled using a [number line](https://en.wikipedia.org/wiki/Number_line):

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/number-line.jpg)

*Tom explaining addition and multiplication in terms of a number line.*

Then showed how this would work with complex numbers.

With this, we understood the algorithm and moved onto implementations so we could actually visualise the Mandelbrot set (and associated sets) ourselves.

## Show & Tell

Murray blew us away by implementing a Mandelbrot set visualisation using Jack, the programming language we implemented while reading "The Elements of Computing Systems". He compiled this down using our toolchain and ran it using Leo's [hack-js](https://github.com/computationclub/hack-js) so that we could marvel as we watched a browser struggle to render a visualisation.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/jackelbrot.jpg)

Murray also demonstrated an implementation in Ruby which produced a text-based visualisation using only ASCII characters in the Terminal:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/murraybrot.jpg)

Tom then demonstrated his interactive visualisation of the orbits of certain numbers in the algorithm, first visualising how numbers bounced around on the whiteboard:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/orbits.jpg)

And then showing us a [JavaScript implementation](http://tomstuart.github.io/mandelbrot/escape.html) of the same (hit space to plot random points or click and drag around the canvas).

As well as this, Tom had implemented a more traditional visualisation of the Mandelbrot set that allowed a fix amount of zooming on click:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/mandeltom.jpg)

*Tom demonstrating [his visualisation of the Mandelbrot set](http://tomstuart.github.io/mandelbrot/mandelbrot.html).*

Finally, Tom demonstrated [his visualisation of Julia sets](http://tomstuart.github.io/mandelbrot/julia.html) (mouse over for different sets):

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/julia-sets.jpg)

Chris showed [his impressively fast implementation in JavaScript](http://tuzz.github.io/new-turing-omnibus/9-mathematical-research/index.html) that highlights the effect of the iterations on the visualisation:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/patuzzobrot.jpg)

Matthew wrapped up the Show & Tell by demonstrating his Ruby implementation that produced PNG images of the set:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/mattobrot.jpg)

## Retrospective

* The opportunity for practical exploration in this chapter was generally lauded (particularly after so many theory-heavy topics);
* We discussed whether we intend to read every chapter of the book and, if we do not, how we might bring it to an end;
* We decided to clear out the [[Call for Proposals]] after the meeting to restore a blank slate and free us of a backlog of topics (that might be holding us back).

## Thanks

Thanks to Leo and Geckoboard for hosting the meeting, to Matthew Valentine-House for shepherding the meeting and to Murray, Chris, Tom and Matthew for demonstrating their various implementations.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2015-12-01/pub.jpg)
