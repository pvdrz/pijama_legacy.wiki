Code in Pijama has three representations: AST, MIR and LIR. Here you can find a description of each one of the representations.

# Abstract syntax tree (AST)

After reading source code from a file. Pijama parses it to produce an abstract syntax tree or AST. The grammar of this representation is roughly this one

```
name := alpha+ ("_" alpha+)*

ty := "Bool" | "Int" | "Unit" | ty "->" ty 

bind := name ":" ty

binop ::= "+" | "-" | "*" | "/" | "%" | ">" | "<" | ">=" | "<=" | "==" | "!=" | "&&" | "||"
unop ::= "-" | "!"

literal ::= "true" | "false" | "unit" | integer

block := node*
node ::= node binop node                                               <binary operation>
       | unop node                                                     <unary operation>
       | name "=" node                                                 <name binding>
       | "if" block "do" block "else" block "end"                      <conditional>
       | "fn" name "(" (bind ",")* ")" "do" block "end"                <function definition>
       | "fn" "rec" name "(" (bind ",")* ")" ":" ty "do" block "end"   <recursive function definition>
       | name "(" (node ",")* ")"                                      <function call>
       | name                                                          <variable>
```

This representation can be found inside the `ast.rs` module, except for the `ty` and `bind` expressions that are in `ty.rs`. To obtain this representation you must run the parser in `parse.rs`. No additional checks are done over this representation.

# Mid-level Intermediate Representation (MIR)

This representation is a simply typed lambda calculus with some extensions and it is produced after lowering the AST. This is the representation used to do type checking. The grammar of this representation is

```
abs ::= "λ" bind "." term  <lambda abstraction>
      | binop              <binary operator>
      | unop               <unary operator>

term ::= name                                 <variable>
       | abs                                  <abstraction>
       | term term                            <application>
       | literal                              <literal>
       | "if" term "then" term "else" term    <conditional>
       | "let" name "=" term "in" term        <let binding>
       | term ";" term                        <sequence>
       | fix term                             <fixed-point operator>
```
Some parts of the AST representation are recycled here (`name` and `literal`). Some important differences between MIR and AST are:
- functions are translated to lambda abstractions with a single argument.
- name bindings and function declarations are translated to let bindings.
- recursive functions are translated using let bindings and the fixed-point operator.
- blocks of nodes are translated to sequences or let bindings if the first node of the block is a function definition or a name binding.

The lowering to MIR is not fallible. This representation and the lowering related functions can be found in the `mir.rs` module. Here are some examples of the lowering process.

## Examples
The program
```
fn foo(x: Int, y: Int) do x + y end
foo(3, 2)
```
is translated to
```
let foo = (λx:Int. (λy:Int. (+ x) y)) in ((foo 3) 2) 
```
The program
```
fn rec fact(n: Int): Int do
    if n <= 0 do
        1
    else
        n * fact(n - 1)
    end
end

fact(20)
```
is translated to
```
let fact = (fix (λfact:Int -> Int. (λn:Int. if ((<= n) 0) then 1 else ((* n) (fact ((- n) 1))))))) in (fact 20))
```

# Low-level Intermediate Representation (LIR)

This is the last representation inside Pijama and its the one used for evaluation. It is an untyped lambda calculus with fewer extensions that the one in MIR. The main differences between MIR and LIR are

- Variables are represented using de Bruijn's indices (no names).
- LIR terms are untyped and all the type information has been erased.
- There are no `let` bindings nor sequences.

The grammar for the LIR is the following

```
abs ::= "λ." term  <lambda abstraction>
      | binop      <binary operator>
      | unop       <unary operator>

term ::= "_" integer                          <index>
       | abs                                  <abstraction>
       | term term                            <application>
       | literal                              <literal>
       | "if" term "then" term "else" term    <conditional>
       | fix term                             <fixed-point operator>
```

The lowering process might fail if there are unbound variables in the program. However, those errors are already caught by the type-checker. The lowering process is in the `ctx.rs`. Name removal s done using an stack to keep track of the bounded variables inside each abstraction. Let bindings and sequences are translated using the rules
```
let x = t1 in t2  =>  (λx.t2) t1                     <let derivation>

t1 ; t2  =>  (λx.t2) t1 where x is not free in t2    <seq derivation>
```
Here are some examples of this translation

## Examples
The following MIR program 
```
(let foo = (λx:Int. (λy:Int. ((+ x) y))) in ((foo 3) 2))
```
is translated into
```
((λ. ((_0 3) 2)) (λ. (λ. ((+ _1) _0))))
```