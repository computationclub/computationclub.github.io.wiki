We began our meeting in our new home: the Yellowstone meeting room of [Future Learn](https://www.futurelearn.com). We were greeted by [@tomstuart], two loaves of bread, a rather blunt bread knife, a selection of beverages and a strange waiting room with a towel in it.

[@tuzz] kicked things off by composing a Computation Club theme song on the spot:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/tuzz.jpg)

## Show & Tell

After some obligatory faffing with HDMI cables and USB-C dongles, we began to review what the club had been up to both inside and outside of our recent meetings on raytracing, initially based on [Matt Pharr, Wenzel Jakob and Greg Humphreys' "Physically Based Rendering: From Theory To Implementation"](http://www.pbr-book.org) (PBRT).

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

Finally, [@tuzz] discussed his experimental Ruby framework "[Vivid](https://github.com/tuzz/vivid)" which wraps `pbrt` and allows users to describe animated 3D scenes in Ruby and render them into videos, e.g. [Triforce](https://twitter.com/chrispatuzzo/status/1104167121469272069) and [sphere fly-by](https://twitter.com/chrispatuzzo/status/1105588326281682946). He then wowed us with [a special animation for the club based on the Game of Life set to some techno music](https://twitter.com/chrispatuzzo/status/1131122774041419776); needless to say, we were stunned.

[@urbanautomaton] then showed us his [ray tracer in Rust, "raygrass"](https://github.com/urbanautomaton/raygrass) and how he'd taken the club's mobbed implementation and added anti-aliasing to reduce the Moiré effect in reflections.

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/simon.jpg)

He said that he had based his implementation of reflections on [Peter Shirley's "Ray Tracing in One Weekend"](https://github.com/petershirley/raytracinginoneweekend) but that this seemed incompatible with the approach taken by PBRT.

## Deciding What's Next

With raytracing fresh in our minds, we then suggested potential new topics for the club to tackle together:

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/voting.jpg)

* [Hillel Wayne's "Practical TLA+"](https://www.hillelwayne.com/post/practical-tla/)
* [Leslie Lamport's "The TLA+ Video Course"](http://lamport.azurewebsites.net/video/videos.html)
* [Jamis Buck's "The Ray Tracer Challenge"](https://pragprog.com/book/jbtracer/the-ray-tracer-challenge)
* [Jeremy Kun's "A Programmer's Introduction to Mathematics"](https://pimbook.org)
* [Steve Klabnik and Carol Nichols' "The Rust Programming Language"](https://doc.rust-lang.org/book/)
* [Joel Grus' "Data Science from Scratch"](https://www.oreilly.com/library/view/data-science-from/9781492041122/)
* [The ADUni Video Lectures](https://www.youtube.com/playlist?list=PL7HjUNIdk93ThXvz2Oa_g30Jt3Owwm4HZ)
* [Patricio Gonzalez Vivo and Jen Lowe's "The Book of Shaders"](https://thebookofshaders.com)
* Something to do with [SIMD](https://en.wikipedia.org/wiki/SIMD) (due to [Mison](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/05/mison-vldb17.pdf))
* [Michael Fogus' "10 Technical Papers Every Programmer Should Read (At Least Twice)"](http://blog.fogus.me/2011/09/08/10-technical-papers-every-programmer-should-read-at-least-twice/)
* [James Coglan's "Building Git"](https://shop.jcoglan.com/building-git/)

After sharing reservations about learning a programming language together after not enjoying "7 More Languages in 7 Weeks" and that choosing [@jcoglan]'s "Building Git" might make it awkward for him to attend the club, we voted!

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/board.jpg)

The winner was [Michael Fogus' "10 Technical Papers Every Programmer Should Read (At Least Twice)"](http://blog.fogus.me/2011/09/08/10-technical-papers-every-programmer-should-read-at-least-twice/) with 8 votes with [the ADUni Video Lectures](https://www.youtube.com/playlist?list=PL7HjUNIdk93ThXvz2Oa_g30Jt3Owwm4HZ) in close second place with 7 votes.

We decided it would be best if [@tuzz] and [@mudge] went away and picked an ideal ADUni lecture and one of Fogus' recommended papers respectively for the club to start with and we would decide which to go with on Slack.

And with that (and some hasty tidying away of breadcrumbs), we were done!

## Pub

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2019-05-21/pub.jpg)

## Thanks

Thanks to [@tomstuart], [@urbanautomaton] and Future Learn for hosting the meeting and providing drinks and bread; thanks to all who brought dips and snacks and thanks to [@tomstuart], [@tuzz] and [@urbanautomaton] for demoing their work.

[@tomstuart]: https://github.com/tomstuart
[@tuzz]: https://github.com/tuzz
[@leocassarani]: https://github.com/leocassarani
[@urbanautomaton]: https://github.com/urbanautomaton
[@jcoglan]: https://github.com/jcoglan
[@mudge]: https://github.com/mudge