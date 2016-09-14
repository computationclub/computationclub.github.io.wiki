# Computation Pub Memorandum

Occasionally, we [meet in a pub](http://london.computation.pub/). This page contains a few links and pictures to
serve as a reminder for those exuberant occasions.

## 5th July, 2016

![Panorama](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-07-06/panorama.jpg)

Things people mentioned:

- James C mentioned the book [House of Leaves](https://www.amazon.co.uk/House-Leaves-Mark-Z-Danielewski/dp/038560310X)
- Tom mentioned [`Capybara::Server`](https://github.com/jnicklas/capybara/blob/master/lib/capybara/server.rb)

  > note how `Capybara::Server#boot` polls `#responsive?`, which checks whether `/__identify__` returns success, which depends on behaviour from the `Capybara::Server::Middleware` Rack middleware which wraps the underlying `@app`  
  > also neat how the middleware increments and decrements a counter (inside a critical section) when requests go into and out of the underlying app, so that `#wait_for_pending_requests?` can spin until the counter becomes zero  
  > it’s all pretty nice
- Chris L mentioned [the userR! conference](http://user2016.org/)

## 13th September, 2016

- TODO