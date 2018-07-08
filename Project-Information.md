* The Café compiler was implemented in the Lua programming language, where it interprets a program written in .cafe and converts in an equivalent way to C language.

* Context-free grammar of Café:
  * S -> P
  * P -> inicio V A
  * V -> varinicio LV
  * LV -> D LV
  * LV -> varfim;
  * D -> id TIPO;
  * TIPO -> int
  * TIPO -> real
  * TIPO -> lit
  * A -> ES A
  * ES -> leia id;
  * ES -> escreva ARG;
  * ARG -> literal
  * ARG -> num
  * ARG -> id
  * A -> CMD A
  * CMD -> id rcb LD;
  * LD -> OPRD opm OPRD
  * LD -> OPRD
  * OPRD -> id
  * OPRD -> num
  * A -> COND A
  * COND -> CABEÇALHO CORPO
  * CABEÇALHO -> se (EXP_R) entao
  * EXP_R -> OPRD opr OPRD
  * CORPO -> ES CORPO
  * CORPO -> CMD CORPO
  * CORPO -> COND CORPO
  * CORPO -> fimse
  * A -> fim

* The project was divided into three phases: Lexical Analyzer, Syntactic Analyzer and Semantic Analyzer.
  * Lexical analyzer: The DFA (finite deterministic automaton) of the .cafe language was implemented and all the lexemes were identified, defining their respective token and type.
  * Syntactic analyzer: The LR (0) automaton and the Shift / Reduce table were implemented to perform the syntactic analysis in a Bottom-Up approach.
  * Semantic analyzer: The table of semantic rules was implemented and these rules were attributed after the rule reductions in the process of syntactic analysis, thus effecting the application of semantic translation directed by the syntax.