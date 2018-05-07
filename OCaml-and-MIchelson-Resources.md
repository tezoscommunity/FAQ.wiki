# Resources

## OCaml
* [OCaml Basics - Video tutorials by John Whitington](https://vimeo.com/user20888710/videos) (8 videos)
* [OCaml Basics - Video tutorials by Noureddin Sadawi](https://www.youtube.com/watch?v=Gi58t_pgfJY&list=PLea0WJq13cnCef-3KSU3qWFge9OGUlKx1) (33 videos)
* [The OCaml System: Documentation and User's Manual](http://caml.inria.fr/pub/docs/manual-ocaml/)
* [OCaml Code Examples](http://ocaml.org/learn/taste.html)
* [OCaml Books in English/French/German/Italian/Portuguese](http://ocaml.org/learn/books.html)

## Liquidity
* [Liquidity-lang demo](http://www.ocamlpro.com/2018/02/08/liquidity-smart-contract-deploy-live-demo-on-tezos-alphanet-jfla2018/)
* [Liquidity documentation](https://github.com/OCamlPro/liquidity/blob/master/docs/liquidity.md)
* [Liquidity code examples](http://github.com/OCamlPro/liquidity/tree/master/tests)
* [Compiler - Try Liquidity](http://www.liquidity-lang.org/edit/)

## Tezos
* [Tezos Developer Resources](http://doc.tzalpha.net/index.html)
* [Getting Started with Tezos](https://martin.pospech.cz/post/getting_started_with_tezos/)

## Michelson
* [The Michelson Language](https://www.michelson-lang.com/) - [(Older pdf version)](https://www.tezos.com/static/papers/language.pdf)
* [Michelson: the language of Smart Contracts in Tezos](https://gitlab.com/tezos/tezos/blob/alphanet/src/proto/alpha/docs/language.md)

# FAQ

## What is Michelson?
Michelson is the domain-specific language used to write smart contracts on the Tezos blockchain. Michelson is a stack-based language, it doesn't have any variables. Stack-oriented languages operate on one or more stacks, each of which may serve a different purpose.

## What is Liquidity?
Liquidity is a high-level language to program Smart Contracts for Tezos. It is a fully typed functional language, it uses the syntax of OCaml, and strictly complies with Michelson security restrictions. Liquidity already covers 100% of the Michelson features, and contracts generated with Liquidity can be submitted on the current alphanet.
A formal-method framework for Liquidity is under development, to prove the correctness of smart-contracts written in Liquidity.

## What is the difference between Liquidity and Michelson?
Liquidity is compiled back to Michelson. It is easier to approach as it has local variables instead of stack manipulations and high-level types.

## What is a stack?
A stack is an abstract data type that serves as a collection of elements, with two principal operations: push (adds an element to the collection) and pop (removes the most recently added element that was not yet removed). The order in which elements come off a stack gives rise to its alternative name, LIFO (last in, first out). Additionally, a peek operation may give access to the top without modifying the stack.

## What is OCAML?
OCaml is a general purpose industrial-strength programming language with an emphasis on expressiveness and safety. It is the technology of choice in companies where a single mistake can cost millions and speed matters. It has a large standard library, making it useful for many of the same applications as Python or Perl, and has robust modular and object-oriented programming constructs that make it applicable for large-scale software engineering.

## What is functional programming? How is it different from other languages?
Functional programming is a programming paradigm—a style of building the structure and elements of computer programs—that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data. It is a declarative programming paradigm, which means programming is done with expressions or declarations instead of statements.
In functional code, the output value of a function depends only on the arguments that are passed to the function, so calling a function f twice with the same value for an argument x produces the same result f(x) each time; this is in contrast to procedures depending on a local or global state, which may produce different results at different times when called with the same arguments but a different program state. Eliminating side effects, i.e. changes in state that do not depend on the function inputs, can make it much easier to understand and predict the behavior of a program, which is one of the key motivations for the development of functional programming.
