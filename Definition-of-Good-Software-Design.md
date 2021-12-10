# The Definition of Good Software Design

Well-designed software components have the following properties:
* Flexible – Changes to one part of the system are localized and don’t affect other parts
* Robust – Changes to the system do not result in unexpected breaks
* Reusable – Can be easily reused in other applications

This is inspired by the following definition of [“bad design” as presented by Bob Martin](https://web.archive.org/web/20110714224327/http://www.objectmentor.com/resources/articles/dip.pdf)

1. It is hard to change because every change affects too many other parts of the system. (Rigidity) 
2. When you make a change, unexpected parts of the system break. (Fragility) 
3. It is hard to reuse in another application because it cannot be disentangled from the current application. (Immobility) 

## So how do you achieve good design? 	

Following some key principles guide the develop software components down the path of good design: 
* **Keep it super simple** (KISS)
* **Do one thing and do it well** – [Peter Salus paraphrasing Doug McIlroy in the Art of Unix Programming](
https://en.wikipedia.org/wiki/Unix_philosophy#cite_note-taoup-ch1s6-1)
* **Robustnes Principle** - Be conservative in what you send, be liberal in what you accept ([Postel’s Principle reworded](https://en.wikipedia.org/wiki/Robustness_principle))
* **Abstraction Principle** - "Avoid requiring something to be stated more than once; factor out the recurring pattern". Bruce J. MacLennan, Principles of programming languages: design, evaluation, and implementation, Holt, Rinehart, and Winston, 1983, p. 53
* **DRY** - "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system” - The Pragmatic Programmer : From Journeyman to Master
