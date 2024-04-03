# Resources
* [Test: r5 pitfalls](https://sisc-scheme.org/r5rs_pitfall.php)
* [Test: Convex hull](https://rosettacode.org/wiki/Convex_hull#Scheme)
* [MIT Scheme reference](https://www.gnu.org/software/mit-scheme/documentation/stable/mit-scheme-ref.pdf)
* [Online Scheme](https://inst.eecs.berkeley.edu/~cs61a/fa14/assets/interpreter/scheme.html)

* [vt100](https://github.com/grahamedgecombe/jterminal)

# 3rd Party thoughts

* JLine 3.22.0 : Useful in REPL?

# User interface

Goal is to offer a simple-to-use UI. Elements are:

## Scratch window
A window that allows to edit source code and to pass elements of the source code to execution.  The window should keep the entered source code across invocations.  Note that this is not a REPL, since source code is only executed on an explicit trigger.

## Console windows
Console windows should be avail for the stdin/out/err streams.  All should be connected to the interpreter engine.  The consoles should support vt100 so to support more elaborate output scenarios like implementation of an editor.
* [State of the Termnal](https://gpanders.com/blog/state-of-the-terminal/)
* It should be clarified which UI-toolkit to be used for the UI.

# Scheme language: Continuations and Multiple Values

## Multiple Values

The basic concept is similar to the 'multiple return values'-features of other languages like golang.

Returning multiple values is done by the `values` procedure.  This needs to be executed in a context that installed a continuation able to accept multiple values.  The canonical procedure that install this continuation is `call-with-values`.

* https://legacy.cs.indiana.edu/~dyb/pubs/mrvs.pdf
* https://idiomdrottning.org/multiple-values
* https://man.scheme.org/values.3scheme
* https://www.gnu.org/software/guile/manual/html_node/Multiple-Values.html

# macros / define-syntax

* [Simple examples](http://www.shido.info/lisp/scheme_syntax_e.html)
* http://www.phyast.pitt.edu/~micheles/syntax-rules.pdf

# Continuations

* [Oberlin College](https://www.cs.oberlin.edu/~bob/cs275/Class%20Notes/May/May%205/call-with-current-continuation.pdf) | [local](https://github.com/urschleim/scream/blob/b17/internal/call-with-current-continuation.pdf) - Good examples

# Apple Dylan classic

* Dr Dobbs 1992 : David Betz : https://www.drdobbs.com/architecture-and-design/a-taste-of-dylan/184408854?queryText=dylan
* Dr Dobbs 1994 : https://www.drdobbs.com/tools/the-dylan-programming-language/184409404?queryText=dylan
* Dylan Reference Manual : Infix : https://jim.studt.net/dirm/interim-contents.html
