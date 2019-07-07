# Lexical Guidelines for CNL-CIC

* Lexemes are as long as possible.
* We allow LaTeX style control sequences (\\ followed by one or more a-z A-Z, or \\ followed by a single symbol) with possible arguments marked off by matching {}. There is a tendency for Lean users to rely (sometimes quite heavily) on exotic unicode characters.  This achieves compactness of representation but sacrifices universal readability.  CNL-CIC is intentionally more verbose than CIC. Control sequences with descriptive names are to be preferred in many contexts to exotic unicode, even if the TeXed versions look the same.
* The separator characters are , and ;  These are used to construct lists and tuples.  The comma also has special uses in the prose.
* The delimiters are [,],(,),{,}.  The delimiters must always be correctly paired and nested.  Each left delimiter must be paired with a right delimiter of the same kind.  
  * [] are used for list formation.
  * () are used for grouping formulas and tuples
  * {} are used as control sequence arguments and as "invisible" delimiters.  They are used for sequences of assignments { x1 := v1 ; x2 := v2 } in constructions such as makes and named arguments to functions.
  * { } are used for set theory comprehensions and set enumerations.
  * There should be a control sequence substitutes for these symbols for contexts where these delimiters are not being used as delimiters.  For example, a half open interval [0,1) uses incorrect pairing and will require input something like \halfopen{0}{1}.  
* Comments begin with the % symbol and continue to the end of the line.  The symbol % cannot be escaped. The control sequence \percent provides a way to typeset the symbol.  The symbol % may appear in strings without triggering a comment.
* Strings are delimited with matching " ".  The character " may be escaped (\\") inside a string.  Multi-line strings are not supported at this time; use concatenation. 
* Characters are strings of length 1 and have no special notation.
* The period is used in several ways.  Lexical rules distinguish the cases.
  * A decimal point.   The context is D.D where D is any sequence of digits.
  * A full stop in prose.  The context is N.\<space\> where N is any non-symbolic character.  Use grouping to separate a full stop from symbolic expression: write {3!}. or (3!). at the end of a sentence, but not 3!. 
  * A part of a symbolic operator such as +. or 1 .. 5;   the context is S. or .S where S is a symbolic character or another period.  That is, it must be adjacent to a symbolic character or period, possibly on both sides.  It might be useful to fix once and for all the list of symbolic characters that can combine with the period in a way to make the recognition of full stops context independent.
  * Field accessors. Field access includes notation such as (1+1).to_string.  A field accessor is a single period (not preceded by a symbol) followed (without space) by an atomic or hierarchical identifier.   
  * namespaced identifiers.  An atomic identifier is an alphanumeric sequence that does not begin with a digit.  Except variables (a single alphabetic character followed by digits and _ and') are not counted as an atomic identifier.  A hierarchical identifier is two or more atomic identifiers separated by periods (without spaces).  The sequence following the final period may be a variable or a sequence of digits rather than an atomic identifier.  Namespaces are automatically created for each file and each inductive type.
* The comma has several uses:
  * Prose multisubjects (x,y are parallel); prose serial subjects (x,y are integers); prose names (positive integers x,y); prose clauses (if x, then y).
  * the separator for quantifiers \\lambda x, x > 0.
  * ordered tuples (for all pairs (x,y), x < y) (it is recommended to curry rather than use tuples as function arguments); 
  * set enumerations (X = {0,1,2}); 
  * destructuring of structures with only a few fields (let (x,_) := (t : { X // P X}) in Q x).
  * Note that commas are not used in lambda terms with several bounds variables (\\lambda x y z, x+y+z) and are not used in function declarations and applications (f x y z). 
* The primary use of the colon is for type annotations.  Use the control sequence \mid (a vertical slash) for set comprehension.  
  * The colon also introduces parser extensions.  (This is experimental.) The syntax is [:parser_name blah] for special parsing of blah using the parser extension named parser_name.  Other matching delimiters can be used as well {:parser_name blah} and (:parser_name blah).  The syntax block requires matching delimiters only for the kind of delimiter on the outside of the block.  Comment % and string " characters lose their special meaning in the syntax block.  Thus in (:parser1 blah), in blah the characters %,",[,],{,} lose their special meaning. 
* \\- can be used to give hyphenated tokens Riemann\\-Hilbert, etc.
* The vertical slash introduces cases for inductive types and match statements.
* A lexical rule needs to distinguish between top-down-operator precedence parsing of formulas and other text.
