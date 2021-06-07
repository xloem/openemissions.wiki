## pysdr
https://pysdr.org/
### Section 2 Frequency (1 was just describing the book)
## A Foundation in Digital Communication
https://www.afidc.ethz.ch/A_Foundation_in_Digital_Communication/Getting_the_Book.html video lectures: https://video.ethz.ch/lectures/d-itet/2013/spring/227-0104-00L.html
### Chapter 1 Notation
A signal is any real or complex valued function of time.  Mirroring or reflecting a signal means amplifying it by a factor of -1, not reversing its behavior in time.

All symbols used in the book are concisely explained starting page 869.
### Chapter 2 Signals Integrals Sets
An integral is a calculation of the total area between u(t), u = 0, and defined or undefined bounds of t.

For the purpose of digital communications, the integral of a complex-valued signal is defined as the separate integral of its real and complex parts each with regard to real-valued t, summed together as a complex number. 
 Some functions are not considered integrable.

||u||_1 is notation for the full integral of the magnitude of u: Int[ |u(t)|, t=-inf...inf]

- Int[a u + b v] = a Int[u] + b Int[v]
- Int[u*] = Int[u]*
- Re(Int[u]) = Int[Re(u)]
- Im(Int[u]) = Int[Im(u)]

- | Int[u] | <= Int[ |u| ]
- Int[ |u + v| ] <= Int[ |u| ] + Int[ |v| ]
- ||u + v||_1 <= ||u||_1 + ||v||_1

Left off at section 2.5 : Sets of Lebesgue Measure Zero

### Chapter 12 Stochastic Processes
A probability space is defined as (O, F, P), where O is the set of all possible states (outcomes), F the set of all groups among O that could be of interest (categories of events), and P(F) the probability of the events.

A random variable is defined as a real-valued function of an outcome O.

A random or stochastic process or function is defined as a function of both outcome and time, all in the same probability space.

If outcome is held constant, the stochastic process is a random signal x or x(), called sample-path, trajectory, or sample function.  Similarly time may be fixed to consider a stochastic process as a random variable, X(t) or X_v, which is called a value process or a sample of a process.  The realization of these values is x(t).

Statistics, such as having a zero mean or finite variance, apply to a stochastic process if they apply to every random variable that compose that process.

Stochastic processes may be either discrete-time, X_v, or continuous-time, X(t).

The book contains [ten exercises on this content](AFIDC Exercises Ch12) starting on page 218.  Left off at 12.2 .

## Principles of Digital Communication I
https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-450-principles-of-digital-communication-i-fall-2009/
