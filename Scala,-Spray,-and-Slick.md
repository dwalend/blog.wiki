Outline for a half-hour talk at HMS Catalyst

Scala
  What?
    Scalable programming language
  Pros
    Gentle learning curve from Java
    Out Javas Java in all but community and uptake
    Thinking about a problem results in clear, compact code 
      Immutable structures and functional programming help make code understandable
      Even makes DSLs practical (Spray routes and URLs)
    Best match for the next 15 years of hardware dev
      Immutable, functional programming lets you use all the cores
      Distributed, large scale. Spark sped up Hadoop by 100X. Akka and Storm are both Scala projects.
      Can be compiled to GPU and to Javascript
      Spray rewrite of underlying code to use Akka streams will not change existing spray routes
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

