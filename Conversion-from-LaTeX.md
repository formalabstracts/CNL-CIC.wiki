# LaTeX Conversion

The primary input mode for the CNL will be LaTeX.  There will be a simple tool that converts LaTeX to CNL text. It will be simple in the sense that it
will not be aware of LaTeX semantics (no macro expansion, for example). Here are a few design requirements for the conversion tool.  

* Unicode conversion.  A list will give standard control sequences and their unicode equivalents \lt for <, etc.
* Ignored symbols: A list will be maintained $, \[, \], \left,  \right, spacing, etc.  Generally math fonts will be assumed to be semantically significant \mathcal, \mathbb, etc.
* Ignored environments: A list will give ignored environments \begin{remark} \end{remark}, etc.
* Declaration conversion: A list will give environments \begin{definition}[name] ... \end{definition} that convert to declarations: Definition name ... .
* Itemized lists and enumerations: the LaTeX CNL package will provide several environments for itemization of CiC constructions such as structures, match constructs, make, etc.  Conversion will generated the appropriate CNL constructs.
* Conversion must retain alignment information (& \\\\) of some LaTeX environments (such as converting a matrix to a list of lists) and drop alignment of others (as in equation alignment).  
* The CNL will support control sequences (for example \EulerMacheroni for \gamma) with possible arguments.  Curly braces can be used in the CNL to give non-displayed groupings as in TeX.  It is expected that many control sequences should pass directly to the CNL in this way.
* The LaTeX will contain a preamble and postscript that can be omitted from the CNL.  The main CNL body will be wrapped in an environment, say \begin{cnl} \end{cnl}.
* Subscripts and superscripts. 
  * Fine placement of subscripts and superscripts can be achieved with control sequences in such a way that only the semantic content is passed to the CNL.  For example, a LaTeX control sequence should specify the subscript placement for hypergeometric functions.  
  * Non-power meanings of subscripts (such as contravariant indices in tensors) should also be handled with control sequences.
* The lists above should be customizable. 