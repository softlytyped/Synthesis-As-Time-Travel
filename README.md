# Synthesis as Time Travel

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25031485.svg)](https://doi.org/10.5281/zenodo.25031485)

[Synthesis-As-Time-Travel.pdf](Synthesis-As-Time-Travel.pdf) is the book.

## Abstract

This thesis has grown out of an innocent-looking question, namely what a program does after a fractional, a negative or an imaginary number of steps. The question has led, from very little more than the assumption that a program is holomorphic in time, to the conclusion that synthesis is the imaginary-time execution of a type checker.

The first act should persuade the reader that the question is rather less strange than it sounds. We are all in the habit of supposing that a program runs for a whole number of steps; but a reversible program for which the steps add and depend holomorphically upon time may be run for any complex time we please, and, once the conventions have been settled, in only one way. In real time its states are merely rotated, and lose nothing; in imaginary time they come to rest, by nothing but gradient descent, upon whatever states the program leaves unaltered.

What we should like, then, is a program which leaves unaltered just the terms which a type checker accepts. A type checker, unfortunately, does not give the term back at all; it is given a term, and it returns a verdict. But the verdict, after all, is only a single bit, and a bit is the very thing upon which the bit flip may be run. Follow, then, a single candidate through the type checker and back again. It is handed to the type checker, which is run as far as its verdict. The bit flip, which leaves the sum of its two states as it was and reverses their difference, is run upon the verdict, with acceptance in the place of the sum and rejection in the place of the difference. Lastly the type checker is run backwards, so that its work is undone step by step, and the candidate is given back: unaltered if it was accepted, and with its sign reversed if it was rejected. In other words, the type checker has been made into a reflection, which treats the accepted terms as the bit flip treats the sum of its states, and the rejected terms as it treats their difference. In imaginary time this reflection leaves every accepted term exactly as it was, and diminishes the coefficient of every rejected term. Provided that there was something to begin with among the accepted terms, the normalised state tends, in the limit, to a state of the accepted terms alone. To run a type checker for an imaginary time is therefore, as was promised, to synthesise.

It should not be supposed that synthesis is thereby made easy; the second act is concerned with the question how difficult it is. For a given prior the difficulty belongs to the specification, and no change in the manner in which the specification is written, which I call a frame of reference, makes any difference to it. What a frame of reference can alter is the work of finding a solution, which a decomposition into lemmas may make very much less; so that there is a second part to the difficulty of a synthesis, which is the difficulty of finding a frame of reference in which the work is small. It should be noticed, too, that an observer who may run the type checker, but may never inspect it, can learn nothing of a specification, beyond the names of its candidates, and how the prior is shared among those which fail alike, which is not contained in its partition function, a function of one complex number for each place at which a rule instance may fail; and a reader who is acquainted with statistical mechanics should not be surprised to find that the difficulty is carried by the zeros of that function. On the way, the act considers the surfaces across which a specification is entangled, its factorisation into lemmas, and a closed field in which types are projectors and propositions are subspaces.

The third act is given to observation, and to the question where the difficulty of a computation lies. It finds that to run a machine is to synthesise its run without search, since a machine brings with it a frame of reference in which its specification is already decomposed; it observes the zeros as the specification grows, and as a change of the frame of reference moves them; it finds that one polynomial counts the solutions, decides whether there is one, and finds the best of the programs, according to the algebra in which it is read, and that real time ‘counts’ where imaginary time ‘finds’; and it ends with three observers, who pay for hardness in three different units, according to the norm which each of them restores, and with the work of synthesis, which is the one quantity in the theory that is not the same in the two directions of time.

The thesis stops there, leaving the applications of the theory to another occasion. A coda looks ahead, sets the work beside that of others, and brings this thesis to a close.

## Two teasers for Book Two

![The front endpaper of Book Two](book-two-teasers/front-endpaper.jpg)

*The front endpaper.*

![An interlude spread of Book Two: the zero surface of the partition function for superoptimising a sorting network whose correctness is split between two clocks](book-two-teasers/interlude-spread.jpg)

*An interlude spread.*

## Licence

The book and the teasers are shared under the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) licence: you may share them freely with credit, but you may not sell them or share altered versions.

## Errata, and conversation

If you spot an erratum, or would simply like to reach out and chat, please open an issue on this repository. I should be very glad to hear from you :)
