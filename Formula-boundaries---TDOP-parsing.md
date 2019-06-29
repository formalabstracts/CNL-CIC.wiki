# Lexical formula boundaries for top-down-operator precedence parsing (TDOP)

The CNL-CIC uses two kinds of parsing: parser combinators (for prose) and TDOP parsing (for formulas).  A lexical rule separates the two types of text (combinator versus TDOP expression).  Most parsing is executed through parser combinators, but some subexpressions are passed to a TDOP parser.  The two types of text can be nested within each other recursively.

* Boundaries between prose and formula. A formula is as large as possible and must contain at least two tokens, subject to the following boundary conditions.
  * a full stop "." is never part of a TDOP expression.  A full stop must never be nested within delimiters; it is always at the top level.
  * Formulas do not include separators (comma and semicolon), except as nested by delimiters.  For example, in [x+y; z-x], the subformulas x+y and z-x are TDOP expressions, but the high level structure [ _ ; _ ] is by combinators.
  * an assignment (:=) is never part of a TDOP expression, except as nested by delimiters.
  * prose words cannot be part of a TDOP expression.
  * Any subexpression parsed by either means must have matching delimiters.
  * parser extensions [:parser_name blah] are treated as atoms by both types of parsers.
  * no boundaries may separate a control sequence from its arguments.  In particular, the number of arguments of a control sequence must be available to the lexer.  Each control sequence is classified as TDOP-like or combinator-like, and this classification must be available to the lexer.  To separate a control sequence from its arguments, it may be surrounded by delimiters.  For example {\\cos} is the function and \\cos{x} is the evaluated function.
  * each token of a TDOP subexpression is a delimited expression (by parentheses, etc.), a variable, a symbolic operator (with precedence, etc.), a number, string, a TDOP-like control sequence and its arguments.

* TDOP parsing follows the following conventions. 
  * symbolic operators have precedence level, fixity.
  * the state of the parser is immutable during the parsing of a TDOP subexpression.
  * TDOP parsing occurs before metavariable insertion.  For example, 0 is treated as an atom rather than an object that triggers the type-class has_zero.
  * consecutive nonsymbols are grouped into a single unit, treated as function application of the first to the others.
  * precedence
    * Control sequence arguments have the highest precedence
    * Function application has the next highest precedence.  Usual left-to-right application is used.
    * A postfix operator is one whose primitive ends with a symbol.  It has the next highest precedence. It associates to the left:  3!! = (3!)!
    * Otherwise a prefix operator is one whose primitive begins with a symbol.  It has next highest precedence.  It associates to the right - - 3 = - (- 3). Incidently, we give no support for
the overloading of the minus sign as both a unary operator - x and
as a binary operator y - x.  Note, however, that -3 (without space) is a single
lexeme. 
    * Otherwise, an infix operator is one whose primitive begins and ends
with a variable argument.  It has lower precedence than previous cases of application,
postfix and prefix.  Its precedence and associativity may be set by
the user.  For an infix operator to be given associativity, it must
have a single symbol (flanked by variable arguments): x + y.  
    * Propositional chaining is supported, by declaring an infix symbol to be conjunctive.  The infix symbol then has the same precedence as = (and associativity does not apply).  It should only be used in operators yielding a prop.  Iterated conjunctive infixes are chained together with conjunctions: x < y = z > u becomes x < y and y = z and z > u.
    * A longer infix pattern can also be declared as conjunctive.  Either the first or the last unit can be expanded as conjunctions.  Thus if x % y %' z is a conjunctive infix pattern, then (a % b % c %' d) expands as (a % c %' d) and (b % c %' d). And (a % b %' c %' d) expands as (a % b %' c) and (a % b %' d).  This allows chaining of congruences (modulo an ideal).

* Thus TDOP parsing can be viewed as first placing nonsymbols together into
function application groups; then agglomerating those groups at the
end by applying postfix operators to them; then agglomerating at the
front by applying prefix operators; then finally applying top-down
operator precedence to the entire symbolic expression.

