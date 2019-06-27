

# Project overview

* **Project period**:  June 23-August 15, 2019.
* **participants**: Jesse Han, Tom Hales.
* **division of labor**:  Both work on all aspects of the project, but Tom will focus on grammar specification and TDOP formula parsing, and Jesse will focus on parsec parsing in Haskell.
* **interaction**:  We will have meetings in person at least once weekly, and daily electronic contact in various forms.

# Project objectives:

* The Forthel language will be adapted to support CiC style type theory with non-cumulative universes and quotients. This includes an explicit specification of nonterminals and production rules for
the language, a specification of the primitive nonterminals, and specification of the special sentences
that are used to extend the set of nonterminals.

* Forthel syntactic sugar will be retained for all its standard features such as chaining of equalities and
inequalities (a < b < c = d),  generalized syntax for handling of quantifiers, synonyms, etc.

* The language will include counterparts to all Lean theorem prover declarations. It is not
necessary to implement all non-declaration language features from Lean (such as Lean instructions).
Some linguistic latitude is allowed in CNL counterparts to Lean declarations; narrow conformity to Lean is not required.

* The parser should support unicode input.

* A parser for that language will be implemented, based on the Parsec tool in Haskell, with somewhat understandable error messages.

* A top-down operator precedence (TDOP) parser will be implemented for formula parsing.
(We will roll our own.)

* The language will support the Cabarete-mode of Lean proposed in 2018.
This includes support for structure satisfaction and embeddings (which are mechanisms that replace explicit inheritance), bundled structures, and OCaml-style "destructive substitution" (aka fibers) of structures (Ocaml records), etc.

* The language should be designed with increased high-level automation in mind of Lean features that mathematicians are unlikely to care about. We impose no specific
design requirements now.  Example to keep in mind are
automated default rules for instance creation (Floris's Quy Nhon rule), automated universe level generation,
automated structure debunding rules for type classes.

* The language should be designed with eventual
integration with LaTeX in mind, but we impose no specific design requirements at this point.

* A series of tests and debugging code will be developed to test the correctness of implementation.

* The Haskell code should be professional grade: readable, documented, extensible.

* Successful completion of the project means that people other than project members are able to download
and install our project, write scripts in the CNL, and run the parser on those scripts,
obtain the parse tree is successful, and receive useful error messages on failure.


# project non-objectives (these should come later):

* translation from linguistic parse trees to logic-math syntax.
* full type-checking in Lean.
* a TeX mode for the language.
* support tools  such as VSCode mode or Emacs mode for the language.
* integration with Gerby/PlasTeX for Stacks-like search and browsing.
* content written in the CNL.
* translation from Cabarete-mode to Lean.
* universe implementation.

# Tools and Documentation for the project.

* Github.  I'll set up a github repository at github.com/formalabstracts.  We will review each other's pull requests.

* Haskell.  Reference: Programming in Haskell, Graham Hutton, Second Edition, Cambridge University Press, 2016.


* Forthel-Naproche-SAD.
Read  [Syntax and Semantics of the Forthel Language](http://nevidal.org/download/forthel.pdf) A. Paskevich, 2007.
[Download and install](https://files.sketis.net/Isabelle_Naproche-20190418/) the system 2019 version of the system.

* [Naproche-SAD source files](https://github.com/Naproche/Naproche-SAD)

* "An argument for controlled natural language for mathematics"

* Parsec parser.
See documentation at https://wiki.haskell.org/Parsec.  Follow the links to useful blog posts and other docs.
http://hackage.haskell.org/package/parsec
Keywords describing the parser: combinators, monadic, continuation-style, lazy evaluation,

* top-down-operator precedence parsing.

* Cabarete-mode notes ("satisfaction in Lean" talk at CMU in 2018).




