# LaTeX Conversion Guidelines

The primary input mode for the CNL will be LaTeX.  There will be a simple tool that converts LaTeX to CNL text. It will be simple in the sense that it
will not be aware of LaTeX semantics (no macro expansion, for example). Here are a few design requirements for the conversion tool.  

* Unicode conversion.  A list will give standard control sequences and their unicode equivalents \lt for <, etc.  (Or use a unicode compatible version of tex such as xelatex, lualatex, or utf8 package with pdflatex.
* Ignored symbols: A list will be maintained $, \[, \], \left,  \right, spacing, etc.  Generally math fonts will be assumed to be semantically significant \mathcal, \mathbb, etc.
* Ignored environments: A list will give ignored environments \begin{remark} \end{remark}, etc.
* Declaration conversion: A list will give environments \begin{definition}[name] ... \end{definition} that convert to declarations: Definition name ... .
* Itemized lists and enumerations: the LaTeX CNL package will provide several environments for itemization of CiC constructions such as structures, match constructs, make, etc.  Conversion will generate the appropriate CNL constructs.
* Conversion must retain alignment information (& \\\\) of some LaTeX environments (such as converting a matrix to a list of lists) and drop alignment of others (as in equation alignment).  
* The CNL will support control sequences (for example \EulerMacheroni for \gamma) with possible arguments.  Curly braces can be used in the CNL to give non-displayed groupings as in TeX.  It is expected that many control sequences should pass directly to the CNL in this way.
* The LaTeX will contain a preamble and postscript that can be omitted from the CNL.  The main CNL body will be wrapped in an environment, say \begin{cnl} \end{cnl}.
* Subscripts and superscripts. 
  * Some subscripts in LaTeX are intended as part of the identifier: x_1 as variable name rather than a function x applied to 1. We wrap subscripts as identifiers in a special control sequence \var{x_1} that controls translation to CNL. Curly braces are stripped: \var{x_{33}} converts to x_33. Additionally, we may keep a list of regular expressions for subscripts that must be treated as part of the name.
  * The default translation of T^k is a function call T.sup k, controlled by type classes.
  * Similarly, T_k converts to T.sub k, and T_i^j converts to T.subsup i j.
  * Fine control of placement of subscripts and superscripts can be achieved with control sequences in such a way that only the semantic content is passed to the CNL.  For example, a LaTeX control sequence should specify the subscript placement for hypergeometric functions.  
  * Non-power meanings of subscripts (such as contravariant indices in tensors) should also be handled with control sequences.
  * Underscore syntax from CiC should be avoided.  Use CamelCase rather than snake_case.  It might be necessary to find a replacement (such as a special control sequence) for the CiC wild card '_' character.
* Pretty printing.  Identifiers will appear in both math mode and text mode, but should be typeset in a uniform manner.  Unlike most text, identifiers are case sensitive.  
* The lists above should be customizable. 

## LaTeX package supporting CNL
* The [listings package](http://mirrors.rit.edu/CTAN/macros/latex/contrib/listings/listings-devel.pdf) shows how to customize LaTeX for printing code in different programming languages.
* It would be convenient to modify category codes to provide a simple way to input correctly typeset identifiers into a LaTeX document (such as a prepended prime: `ident).  This should handle spacing, special characters such as underscores and primes, and font selection.
* Spacing defaults should be modified.
   * Greater space is usually needed after commas in math mode $x, y, z : A$.  Also, a large space is needed after the quantifier comma: there exists $x, x > 0$.   
   * Adjacent symbols in math mode does not mean multiplication, but function application: f~x.  The space should disappear if parentheses are used: f(x)
* There should be a comprehensive list of semantically aware control sequences that are typeset in special ways. For example, distinctions should be made between [x,y] as commutator, Lie bracket, closed interval, etc.  (Of course, type class resolution and overloading can also be used.)