Problems of Javascript :

1. It gave freedom but some other problems exists
2. Problems in creating production ready documentation
3. problems in developer tooling as there is no type checking
4. AI solves better as in typescript , more context is provided


Typescript does --->
1. Type Checker
2. maintain the code consistancy

How Typescript works---->

TS code -> lexer (do tokenize) -> parser (create AST) -> Binder (Symbol table,parent pointer, flow node) -> Checker (syntax check) -> Emmitter (strip of the types and convert to js) ->JS