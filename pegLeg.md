I thought it might be interesting to look at generating some simple interpreter for a tiny language with a parser generator. For an embedded system. [peg/leg](http://piumarta.com/software/peg/) looked like a reasonable choice as it generates a C language recursive decent parser using an extended [parsing expression grammar (PEG) syntax](https://en.wikipedia.org/wiki/Parsing_expression_grammar) with a lex/yacc feel.

I downloaded the source from http://piumarta.com/software/peg/, and poked around the source tree. I found the documentation rather scant -- but there are some good examples in the examples/ sub-directory. We'll start by examining some of these. Examining  examples/Makefile, we see examples are 
1. test
1. rule
1. accept
1. wc
1. dc
1. dcv
1. calc
1. basic
1. localpeg
1. localleg
1. erract

We'll examine these one-by-one below; but first, we'll scan [Wikipedia/PEG](https://en.wikipedia.org/wiki/Parsing_expression_grammar) to give us some background info, then divert to [the original paper](http://bford.info/pub/lang/peg.pdf) as Wikipedia raised more questions.

# PEG
PEG is stylistically similar to a combination of Regular Expressions (REs) and Context-Free Grammars (CFGs). PEG differs from RE in that it is always greedy and doesn't backtrack. It differs from CFGs in that the choice operator, '/', selects the first match in PEG, while it, '|', is ambiguous in CFGs. 

Given expressions `e1` and `e2`, PEG rules defining a new expression, `e`, look like this:

* `e <- e1 e2`   ; meaning e1 followed by e2.
* `e <- e1 / e2` ; meaning e1 or if not e1 then e2.
* `e <- e1*`     ; meaning zero or more e1s in a row.
* `e <- e1+`     ; meaning one or more e1s in a row.
* `e <- e1?      ; meaning none or one e1.
* `e <- e1 & e2` ; meaning e1 so long as it is followed by e2, but not consuming e2.
* `e <- & e1 e2` : meaning e2 so long as it is preceded by e1.
* `e <- e1 ! e2` ; meaning e1, so long as it is not followed by e2, and not consuming e2.
* `e <- ! e1 e2` ; meaning e2, so long as it is not preceded by e1.
* `e <- 'abc'`   ; meaning the literal string 'a' followed by 'b' followed by 'c'. 
* `e <- [ac]`    ; meaning a character with that is either 'a' and 'c'.
* `e <- [a-c]`   ; meaning any character with values between and including those of 'a' and 'c'.
* `e <- [a-cz]`  ; meaning either any character with values between and including those of 'a' and 'c' or 'z'.
* `e <- ( a / b ) c`; meaning ( a or if not a then b ) all followed by c.

Any PEG can be directly converted to a recursive descent parser.