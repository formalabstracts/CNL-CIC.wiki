# Sections

A CNL document can be divided into sections of different level.  Scoping is achieved
through sections.

The levels from shallowest to deepest are 
1. document (or article),
2. section,
3. subsection,
4. subsubsection. 

There is also a generic term _subdivision_ that can be used for levels of arbitrary depth.
Starting a new subdivision creates a new "section" at one level deeper than the current depth.
For example, a new subdivision within a section is equivalent to a subsection.  A new subdivision
within a subsubsection is equivalent to a subsubsubsection.

A section does not need to be explicitly terminated.  A new section at equal or shallower depth
effectively terminates the current section.

A section can also be explicitly terminated with an _end_ (end section, end subsection, end subsubsection,
or end subdivision).  The section must be given a label iff the end of section is given
a label (assuming an explicit end).  The end statements must be properly nested (each subsubsection matched with end subsubsection, etc.).  An end statement brings the scope to the next shallower level.