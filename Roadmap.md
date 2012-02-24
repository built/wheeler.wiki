This is a general roadmap for the Wheeler programming language. Everything has been lumped together here for the time being. These are notions for the future direction of the language and its implementation. Feedback is appreciated.

Topics w/ TO-DOs:

1. Interpreter
2. Syntax
3. Ordering
4. Term rewriting
5. Complete use of categories (Homoiconicity)
6. Arithmetic
7. Debugging Tools


Interpreter
----------

### Overview
The current Wheeler interpreter is written in Python. It was written in a TDD style as the language was being explored. It uses an external library (AssociativeTools) for the core "Category" data structure. It has a REPL (read-eval-print-loop), named 'bigwheel', and an interpreter simply named 'wheeler'. The REPL has some basic functionality and uses a prelude script to bootstrap, similar to other languages such as Haskell. The REPL and the interpreter share most of the same code base.

### Code

The interpreter code is a complete mess. It's a tangle of metaphors, terms, and assumptions that changed as Wheeler was being developed. The interpreter is split between lexer/parser functionality and self-parsing. This schism has increased code complexity. The interpreter was also built with a TDD approach which means there are a lot of "simplest things" scattered around that have added to the complexity. There have been some bugs that would have been preventable with a typed language. Using an external library was a win for development, but it is a pain in the ass for people to download and try Wheeler.

This needs to be rewritten from scratch, probably in a language with a type system. Wheeler needs to be a fully self-parsing, character-driven system. There needs to be an explicit design for the interpreter. Tests are useful and should be definitely continued. Emergent design (via TDD) is probably not as useful for this project. The entire system should be a single install. People should be able to download, install, and launch the Wheeler REPL in under 5 minutes.



### REPL
The REPL is immature and lacks many features you'd expect, such as the ability to arrow around to edit text or a history buffer. The prelude system seems adequate but the mechanism for built-in categories isn't really developed at all. The dump command has stopped working (it bombs out). There are no debugging tools.

The REPL needs to take advantage of a curses-style library or something similar. It needs a history buffer and tab completion. The interpreter itself should be considered to be a part of the category system, and code you write in the REPL should be able to affect changes in the REPL, like Squeak, etc.. An inspector or pretty-printing dump command should be implemented. A debugger that can step through or trace logic would be very useful. Obviously a 'watch' feature should be trivial to implement.



### Other implementations and extras
The current interpreter has not built-in graphics system or any way to interact other than textually.

Creating a version of Wheeler hosted in a web-browser would open up many interesting possibilities, such as manipulating the DOM as a graph of categories. This also could make for a simple way for people to get their first exposure to the language. One of the problems with Wheeler is that you have to load in data to operate on. With a web browser, the page you're on is a ready source of data to explore. This would likely require a Javascript implementation of Wheeler. That might be more feasible once a stable version of the new regular interpreter is developed, which can then be adapted to JS.

Similarly, a platform-neutral graphics package (SDL?) could be added on to the main Wheeler interpreter. Possibly even a visual environment to work in, again like Squeak. Wheeler's category system seems well-aligned with graphical and multimedia representations.

##### TO DO:
* Write new interpreter
* Add line editing, history, and tab-completion to REPL
* Browser version
* Graphics/Multimedia integration

 
Syntax (!)
----------

One of the early values for Wheeler was to have no syntax. The idea was to maintain the purity of the language as long as possible. It's now well overdue for some syntax as limits are quickly being hit for developing practical code.

### Some Basics

Wheeler is currently line-oriented. Each line is a statement. Instead, a statement terminator is needed.  A period (.) as in Prolog or Erlang seems like a good choice. A terminator will allow multi-line code and also multi-line strings which would be very helpful. Many languages use a semi-colon, but I think that is best reserved in case a terminator for clauses is needed. (Again, as in Erlang.)

A comment syntax would be both useful and welcome. Picking a comment marker seems contentious. Since Wheeler is already at home in the console, like Python and Ruby, perhaps a hash (#) is sufficient? One worthwhile thing to note: Since Wheeler makes no distinction between data and code until runtime, comments would be accessible to the code.


### Transitions

At present, transitions look like this:

    transition (pattern foo bar) (action baz)

In the near future they will look like this:

    foo bar -> baz


### Concise Relations

It is repetitive to keep saying similar things over and over. Here is a snippet from an Adventure game in Wheeler:

    "Great Hall" Foyer
    "Great Hall" Conservatory
    "Great Hall" Parlor
    "Great Hall" Kitchen
    "Great Hall" "Dining Room"
    "Great Hall" "Servant's Quarters"
    Parlor Study Conservatory

It establishes the relationships between rooms. The "Great Hall" is adjacent to most of the rooms. Repetition like this is surely an indication of a problem. 
With better syntax we could say this:

    "Great Hall" (Foyer, Conservatory, Parlor, Kitchen, "Dining Room", "Servant's Quarters")
    Parlor Study Conservatory
    
Note the commas. When there are commas, it's a list of items to be related. (Without, it's a relation.)

Another option is to use brackets instead of parentheses and skip the commas.

##### TO DO:
* statement terminator
* multi-line code/strings
* comment marker
* transition arrow syntax
* Concise relation syntax




Libraries
----------
Wheeler currently has no way to pull in external code, aside from a primitive load command in the REPL.

There needs to be a way to "join" the current context with some other context in order to pull in category libraries. For the time being this would apply to external libraries, but eventually this would also apply to external systems.

Interacting with other languages would be nice too. Integration with C through some kind of FFI would be a huge win. This would involve a bit of thought as to how the categoric style could work with external code.

##### TO DO:
* enable use of external Wheeler code
* FFI


Ordering
----------

Order doesn't much matter to Wheeler. Unfortunately there are times when it really does matter to the programmer. There are two types of ordering planned for Wheeler expressions: ordinal and temporal.

Ordinal position is simple to understand. Every term in an expression has a position in that expression. Wheeler will keep track of each expression and the terms in it, including what position each term had in the expression. In this way the programmer can find a term at a given position in an expression

Temporal ordering is a little tricker. Every category (including relations) will have a timestamp associated with it. In this way Wheeler will have a clear timeline of any recurring interactions. Temporal ordering also allows for list/queue behavior and other tricks like journaled values.


##### TO DO:
* ordinal positions
* temporal positions



Term rewriting
----------

Transitions give a lot of flexibility to the language. With proper ordering metadata, transitions could be written that will rewrite terms. This is very much like macros in a Lisp-like langauge. Once term rewriting is in place, many syntactic options become possible. This gives the programmer the ability to create custom syntax and create DSLs. It also gives Wheeler the power to stay internally simple by implement some features with rewriting in a prelude or library.

For example, it could turn this:

    foo bar -> baz

Into this, within the Wheeler interpreter:

    transition (pattern foo bar) (action baz)

##### TO DO:
* term rewriting




Complete use of categories (Homoiconicity)
----------

At present, the concept of "category" in Wheeler is only partially implemented. The language is supposed to treat every character which enters the interpreter as a category, so that literally *everything* is treated as a category. The self-parsing is based on pattern matching for groups of categories. This has an added benefit of letting Wheeler pattern match against data in a dependent-type sort of way. This extends from simple numeric equality all the way to string pattern matching like you might do with a regular expression.


##### TO DO:
* self-parsing, character driven interpreter
* completely homoiconic categories




Arithmetic!
----------

Many, if not most, programming languages start off with arithmetic. That just hasn't fit in well with the evolution of Wheeler. There are some problems, most notably Order of Operations. But, with the changes outlined above, that's probably easy to solve. There are some non obvious solutions here too. One of which is to use rewriting rules to do arithmetic. Seems a bit on the clever side. Another option is to cheat and build arithmetic into the runtime, and offer a categoric interface so that it seems like the right things are happening.

##### TO DO:
* arithmetic operations



Debugging Tools
----------

Because of the way computation is carried out in Wheeler, it would be very handy to be able to trace the logical flow through a Wheeler program. 

##### TO DO:
* debugger/tracer
* visual category inspector



