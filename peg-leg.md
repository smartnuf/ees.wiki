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

We'll examine these one-by-one below; but first, we'll scan [Wikipedia/PEG](https://en.wikipedia.org/wiki/Parsing_expression_grammar) to give us some background info.

# PEG
It says PEGs look similar to context-free grammars (CFGs), but the choice operator selects the first match in PEG, while it is ambiguous in CFG.

PEG grammars look like this
