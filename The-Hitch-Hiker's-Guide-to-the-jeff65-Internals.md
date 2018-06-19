# Fantasy Anticipated Questions

*In which the author fulfils a fantasy of having people ask them technical questions about their pet project.*


## Who is this document for?

This document is aimed at people who either want to contribute to jeff65, or who are just interested in how it works. It's also partially to get some stuff straightened out in my head.


## Isn't Python a weird language to write a compiler in?

[Not](http://pypy.org/) [really](https://legacy.python.org/workshops/1998-11/proceedings/papers/aycock-little/aycock-little.html). There's no technical reason that a compiler has to be written in a compiled language; the main reason that they usually are is that it's traditional to work towards a goal of rewriting the compiler in the language it implements.


## Can normal programmers even write compilers? Don't you need lots of arcane knowledge?

(This one is an actual question that I received.) Yes, us mere mortals can write compilers.

On the one hand, yes, there are a bunch of things that you need to know for writing a compiler that you don't really need to know to, e.g., write a webapp in Javascript. On the other hand, the converse is also true, so it's really a matter of what you're familiar with and what you're interested in; part of the point of this project as far as I'm concerned is to get better at the kinds of things you need to know to write compilers.


## How do you learn this kind of thing?

Personally, a lot of reading and [a](https://github.com/jdpage/tarpit) [lot](https://github.com/jdpage/twelve-magic) [of](https://github.com/jdpage/labrea) learning-by-doing-badly. Admittedly, Woody and I both have formal computer science education; Woody majored in it, and I *was* majoring in it until I switched to mathematics. This was useful mostly because it included a somewhat crunchy (for undergrads) algorithms and data structures course. I understand that the program offered a course in DFAs, which I never took, but could be useful.

There's a well-known book on compiler theory called [The Dragon Book](https://en.wikipedia.org/wiki/Compilers:_Principles,_Techniques,_and_Tools). (This is not the actual title, but if you call it by its real name no-one will know what you're talking about.) I haven't touched it, and it's well-known mostly for being very very tough reading.

Early on, when we were using a hand-coded top-down parser, [Simple Top-Down Parsing in Python](http://effbot.org/zone/simple-top-down-parsing.htm) was helpful, though this had issues due to top-down parsing being more suitable for expressions. We ended up rewriting to use the ANTLR4 parser generator, though I could see this being replaced in the future.

I've heard good things about Ghuloum's [An Incremental Approach to Compiler Construction](http://scheme2006.cs.uchicago.edu/11-ghuloum.pdf), though I've only skimmed it, and we have no followed it's suggested order much at all.

A real gem is Sarkar, Waddell, and Dybvig's [A Nanopass Framework for Compiler Education](https://www.cs.indiana.edu/~dyb/pubs/nano-jfp.pdf), which I'm slowly working through. Jeff65 generally follows the nanopass approach.

