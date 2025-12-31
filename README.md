# Xmascript

Xmascript is an interpreted functional programming language implemented for Xmas 2025 in Python 3.14.

## Formal grammar

This grammar describes the syntax accepted by the tokenizer and the parser.
Whitespace, newlines, tabs, and comments are ignored between tokens.

### 0. Conventions
- Terminals are quoted: "if", "==", "@?", etc.
- ( A ) groups, [ A ] is optional, { A } is repetition (0 or more).
- The grammar is expression-oriented: a file is a sequence of expressions.

### 1. Lexical structure

```ebnf
ignored         := { " " | "\t" | "\n" | comment } ;

comment         := "#" { any_character_except_newline } [ "\n" ] ;

identifier      := ident_start { ident_continue } ;
ident_start     := "A".."Z" | "a".."z" | "_" ;
ident_continue  := ident_start | "0".."9" ;

number          := digit { digit } ;
digit           := "0".."9" ;

string          := '"' { string_char } '"' ;
string_char     := escape_sequence | any_character_except_backslash_or_quote ;
escape_sequence := "\" ( "\" | "n" | "t" | '"' | "'" | any_character ) ;
```

**Notes:**
- The exact string literal acceptance is determined by the tokenizer regex.
- Keywords are tokenized separately; identifiers cannot be keywords.

### 2. Expressions

```ebnf
expression      := assignment ;

assignment      := match_or_if [ assignment_op assignment ] ;
assignment_op   := "=" | "**=" | "//=" | "*=" | "%=" | "+=" | "-=" ;

match_or_if     := match_expr | if_expr ;

match_expr      := "match" expression ":" "(" case_list ")" ;
case_list       := [ case_expr { "," case_expr } [ "," ] ] ;
case_expr       := pattern "->" expression ;

if_expr         := "if" expression "then" expression "else" expression
                 | logical_or ;

logical_or      := logical_and { "or" logical_and } ;
logical_and     := logical_not { "and" logical_not } ;

logical_not     := "not" logical_not
                 | contains ;

contains        := comparison { contains_op comparison } ;
contains_op     := "in"
                 | "not" "in" ;

comparison      := concatenation { comp_op concatenation } ;
comp_op         := "==" | "!=" | "<" | "<=" | ">" | ">=" ;

concatenation   := additive { "++" additive } ;

additive        := multiplicative { ("+" | "-") multiplicative } ;
multiplicative  := exponential { ("*" | "//" | "%") exponential } ;

exponential     := unary [ "**" exponential ] ;

unary           := ("+" | "-") unary
                 | ("io_get" | "io_put") assignment
                 | "error" assignment
                 | access ;

access          := primary { ("@" | "@?") primary } ;

primary         := import_expr
                 | lambda_expr
                 | call_expr
                 | identifier
                 | number
                 | string
                 | list_literal
                 | "(" expression ")" ;

call_expr       := identifier "(" [ argument_list ] ")" ;
argument_list   := expression { "," expression } [ "," ] ;

list_literal    := "[" [ argument_list ] "]" ;

lambda_expr     := "\" [ parameter_list ] "=" expression ;
parameter_list  := identifier { "," identifier } ;

import_expr     := "from" dotted_name "import" import_names ;
dotted_name     := identifier { "." identifier } ;

import_names    := "(" [ name_list ] ")"
                 | name_list ;

name_list       := identifier { "," identifier } [ "," ] ;
```

### 3. Patterns

Patterns are expressions syntactically, but the evaluator only accepts the following shapes as valid patterns:

```ebnf
pattern         := cons_pattern ;

cons_pattern    := pattern_atom
                 | identifier "::" cons_tail ;

cons_tail       := identifier
                 | cons_pattern ;

pattern_atom    := identifier
                 | number
                 | string
                 | ("+" | "-") number
                 | "[" [ pattern_list ] "]" ;

pattern_list    := pattern { "," pattern } [ "," ] ;
```

**Notes on runtime matching (not syntax):**
- identifier patterns bind (always succeed).
- list patterns must match length exactly.
- "x :: xs" matches non-empty lists/strings; head must be an identifier.
- "_" is not special; it is just an identifier by syntax (wildcard-by-convention).

### 4. Operators & keywords (terminals)

- Keywords / prefix forms: `from import match if then else error io_get io_put not and or in`

- Infix operators: `**  *  //  %  +  -  ++  @  @?  ==  !=  <  <=  >  >=  in  not in  ::  ->  =  **=  //=  *=  %=  +=  -=`

## License

Xmascript is a free, open-source software distributed under the [GPLv3 License](LICENSE.txt).
