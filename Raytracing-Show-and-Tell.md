We began our meeting in our new home: the Yellowstone meeting room of [Future Learn](https://www.futurelearn.com). We were greeted by [@tomstuart], two loaves of bread, a rather blunt bread knife, a selection of beverages and a strange waiting room with a towel in it.

[@tuzz] kicked things off by composing a Computation Club theme song on the spot:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/tuzz.jpg)

After some obligatory faffing with HDMI cables and USB-C dongles, we began to review what the club had been up to both inside and outside of our recent meetings on raytracing, initially based on [Matt Pharr, Wenzel Jakob and Greg Humphreys' "Physically Based Rendering: From Theory To Implementation"](http://www.pbr-book.org).

In [@leocassarani]'s absence, [@tomstuart] showed us the club's first attempt at a raytracer: [Raymond](https://leocassarani.github.io/raymond/) and [Tom's fork of it with a minimap](https://tomstuart.github.io/raymond/). We recapped that this was based on our reading of the [introduction from the book](http://www.pbr-book.org/3ed-2018/Introduction.html) and featured a few fundamental concepts:

* The eye
* The film
* Light sources
* Spheres

We heard that the club had since gone on to [mob a new raytracer called "raze"](http://london.computation.club/raze/) which formed the basis of all subsequent experiments including implementing reflections and materials with different reflective properties.

With that, [@tuzz] took to the screen and ran us through the various projects he had built along the way.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/group.jpg)

He began with a faithful translation of [the book's `pbrt` program](http://www.pbr-book.org/3ed-2018/Introduction/pbrt_System_Overview.html) in [Rust](https://www.rust-lang.org) called [ray-tracer](https://github.com/tuzz/ray-tracer). He explained how he had used this to improve his idiomatic Rust knowledge but also to try to remain close to the book's implementation. He highlighted [his implementation of typed vectors of various sizes](https://github.com/tuzz/ray-tracer/blob/master/src/geometry/vector3/mod.rs) as something he was keen to explore in Rust.

However, having been dazzled by [@leocassarani]'s more visual efforts, [@tuzz] then switched:

* https://github.com/tuzz/starlight
* https://github.com/tuzz/moonlight
* https://github.com/tuzz/pbrt
* https://github.com/tuzz/vivid

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/pbrt.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/simon.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/voting.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/board.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/pub.jpg)

[@tomstuart]: https://github.com/tomstuart
[@tuzz]: https://github.com/tuzz
[@leocassarani]: https://github.com/leocassarani