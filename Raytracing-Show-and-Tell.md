We began our meeting in our new home: the Yellowstone meeting room of [Future Learn](https://www.futurelearn.com). We were greeted by [@tomstuart], two loaves of bread, a rather blunt bread knife, a selection of beverages and a strange waiting room with a towel in it.

[@tuzz] kicked things off by composing a Computation Club theme song on the spot:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/tuzz.jpg)

After some obligatory faffing with HDMI cables and USB-C dongles, we began to review what the club had been up to both inside and outside of our recent meetings on raytracing, initially based on [Matt Pharr, Wenzel Jakob and Greg Humphreys' "Physically Based Rendering: From Theory To Implementation"](http://www.pbr-book.org).

In [@leocassarani]'s absence, [@tomstuart] showed us the club's first attempt at a raytracer: [Raymond](https://leocassarani.github.io/raymond/) and [Tom's fork of it with a minimap](https://tomstuart.github.io/raymond/). We recapped that this was based on our reading of the [introduction from the book](http://www.pbr-book.org/3ed-2018/Introduction.html) and featured a few fundamental concepts:

* The eye
* The film
* The camera
* Light sources
* Spheres
* The scene

We heard that the club had since gone on to [mob a new raytracer called "raze"](http://london.computation.club/raze/) which formed the basis of all subsequent experiments including implementing reflections and materials with different reflective properties.

With that, [@tuzz] took to the screen and ran us through the various projects he had built along the way.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/group.jpg)

He began with a faithful translation of [the book's `pbrt` program](http://www.pbr-book.org/3ed-2018/Introduction/pbrt_System_Overview.html) in [Rust](https://www.rust-lang.org) called [ray-tracer](https://github.com/tuzz/ray-tracer). He explained how he had used this to improve his idiomatic Rust knowledge but also to try to remain close to the book's implementation. He highlighted [his implementation of typed vectors of various sizes](https://github.com/tuzz/ray-tracer/blob/master/src/geometry/vector3/mod.rs) as something he was keen to explore in Rust.

However, having been dazzled by [@leocassarani]'s more visual efforts, [@tuzz] then switched to implementing [a ray tracer in Rust called "Starlight"](https://github.com/tuzz/starlight) which produced some mightily shiny scenes:

![](https://raw.githubusercontent.com/tuzz/starlight/master/renders/01-first-render-with-reflections.png)

[@tuzz] explained that he implemented reflections based on his understanding of the book but that the book's treatment was extremely dense so his implementation involved some guesswork.

He then moved on to build another ray tracer based on the [Entity component system](https://en.wikipedia.org/wiki/Entity_component_system) pattern called "[Moonlight](https://github.com/tuzz/moonlight)" using the Rust ECS library [Specs](https://github.com/slide-rs/specs). We briefly touched on the [RustConf 2018 keynote by Catherine West](https://kyren.github.io/2018/09/14/rustconf-talk.html) on this topic.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/pbrt.jpg)

Still not done with raytracing, [@tuzz] then switched to building tooling around the book's `pbrt` program and wrote a [Ruby gem called `pbrt`](https://github.com/tuzz/pbrt) to write [`pbrt` input files](https://pbrt.org/fileformat-v3.html) using a Ruby DSL.

Finally, [@tuzz] discussed his experimental Ruby framework "[Vivid](https://github.com/tuzz/vivid)" which wraps `pbrt` and allows users to describe animated 3D scenes in Ruby and render them into videos, e.g. [Triforce](https://twitter.com/chrispatuzzo/status/1104167121469272069) and [sphere fly-by](https://twitter.com/chrispatuzzo/status/1105588326281682946).

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/simon.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/voting.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/board.jpg)
![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/pub.jpg)

[@tomstuart]: https://github.com/tomstuart
[@tuzz]: https://github.com/tuzz
[@leocassarani]: https://github.com/leocassarani