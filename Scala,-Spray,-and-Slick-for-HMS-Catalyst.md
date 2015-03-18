Outline for a half-hour talk at HMS Catalyst

Scala
  What?
    Scalable programming language http://www.scala-lang.org/what-is-scala.html
      Scales in scope -- scripting, javascript, desktop, servers, distributed
      Scales in experience 
        Use scala as a better Java
        Has deep academic roots, especially Catagory Theory
      Strong support for Procedural, OO, and Functional styles
        First-class functions and higher-order functions allows for custom control flow
        Style support is built primarily from language primitives, not language changes
      Scales in time  
  Pros
    Gentle learning curve from Java -- Use scala as a better Java
      Out Javas Java in all but community and uptake
    Thinking about a problem results in readable, concise code 
      Dijkstra's algorithm with Semirings Java vs Scala
      Immutable structures and functional programming help make code understandable
      Even makes DSLs practical (Spray routes and URLs)
    Best match for the next 15 years of hardware dev
      Immutable, functional programming lets you use all the cores
      Distributed, large scale. Spark sped up Hadoop by 100X. Akka and Storm are both Scala projects.
      Can be compiled to GPU and to Javascript
      Spray rewrite of underlying code to use Akka streams will not change existing spray routes
    Fun
  Cons
    Very tall learning curve
      No barrier between the kiddie pool and the diving well
    Strange academic bias in the community
    Uptake in Islands (Kendall Square, Harbor Innovation District, Waltham reservoirs, and HMS) 
    Extremely poor theatre for consulting because you sit and think

Slick


Spray
  Spray scale-up lets a web server potentially use all IO and all CPU.
  Show URL DSL
  Show Route DSL
