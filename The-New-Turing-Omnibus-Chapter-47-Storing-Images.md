![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/everyone.jpg)

## The Chapter

We began the meeting by welcoming everyone and sharing copies of the chapter. Mike had kindly volunteered to shepherd this meeting and kicked off proceedings by asking how everyone had found the chapter.

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/mike.jpg)

The [quadtree](https://en.wikipedia.org/wiki/Quadtree) data structure was new to some of us and we briefly touched on the power of it as an abstraction over images: affording operations such as scaling, rotation and translation due to its design.

We wondered how the technique might apply to coloured images (rather than the entirely monochromatic examples given in the chapter) and how the difficulty of image operations compared with the manipulation of a raw bitmap.

With everyone confident that we understood the concept, we decided to [mob program a solution in Ruby](https://github.com/computationclub/quad-trees/tree/master), concentrating on getting to a point where we could explore image operations rather than converting images (as "[Encoding images as Quad Trees with Paul Battley](http://peertopeer.io/videos/7-paul-battley/)" already covers that).

Chris took to his laptop in a rare [Emacs](https://www.gnu.org/software/emacs/) sighting at the typically [Vim](http://www.vim.org/)-dominated club.

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/quadtree.jpg)

We began by modelling a quad tree with simple Ruby objects. We debated whether to use domain terms from the chapter and how many different concepts we needed to represent: e.g. did we need separate leaves, branches and trees?

We settled on:

* `Leaf`: an object containing a single boolean value determining the colour of that node with the ability to represent itself as a string (we chose `#` for `true`, `.` for `false`);
* `QuadTree`: an object with four corners (northeast, northwest, southwest and southeast) that could render itself as a string as with `Leaf`.

We began with a `QuadTree` containing four `Leaf` objects and checked that it rendered itself correctly, e.g.

```ruby
white = Leaf.new(true)
black = Leaf.new(false)

puts white
#

puts black
.

tree = QuadTree.new(white, white, black, white)
puts tree.to_s
##
.#
```

We then discussed how to deal with rendering nested quad trees by mapping out how the corners of different trees interleaved on the whiteboard:

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/lines-whiteboard.jpg)

With some judicious use of Ruby's [`zip`](http://ruby-doc.org/core-2.2.0/Array.html#method-i-zip) we were able to combine `QuadTree` and `Leaf` to render successfully:

```ruby
puts QuadTree.new(tree, tree, tree, tree).to_s
####
.#.#
####
.#.#
```

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/lines-code.jpg)

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/cat.jpg)

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/catshead.jpg)

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/cats.jpg)

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/cats2.jpg)

## Show & Tell

* [Chris' Quad Trees / Mandelbrot / Minimax Mashup](http://tuzz.github.io/new-turing-omnibus/47-storing-images/index.html)

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/emacs-web-browser.jpg)

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/mandelbrot-island.jpg)

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2016-04-19/mandelbrot-island-win.jpg)

## Retrospective

TBC

## Thanks

Thanks to Leo and Geckoboard for hosting, Mike for shepherding, Chris L for typing and Chris P for his mashup.
