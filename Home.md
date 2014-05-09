This is a package for developing Haskell in Emacs. It features a wide
a range of tooling, from basic editing to build and interactive
evaluation.

[All wiki pages →](wiki/_pages)

### Manual

* [[Installation]]
* Display
  * [[Syntax highlighting]]
* Editing
  * [[Indentation]]
* Interaction
  * [[History|Interaction History]]
  * [[Haskell Interactive Mode]]
    * [[Sessions|Haskell Interactive Mode REPL]]
    * [[REPL|Haskell Interactive Mode REPL]]
    * [[Loading/compiling|Haskell Interactive Mode Loading files]]
    * [[Querying|Haskell Interactive Mode Querying]]
    * [[Cabal integration|Haskell Interactive Mode Cabal integration]]
  * [[Inferior Haskell Mode]] (deprecated)

### Naming

The name haskell-mode refers to the whole collection of modules in
this package. There is specifically a file `haskell-mode.el` which
defines a major mode called `haskell-mode`. Generally, in this
documentation they will be distinguished by normal font (haskell-mode)
and code font (`haskell-mode`).

### History

haskell-mode has a long history. It goes all the way back
to 1992. Since then, it has received many contributions in many
forms. Some design choices that remain in haskell-mode today are
historical. Some modules are outdated or no longer used, or are used
by a few people.

Historically there hasn't been a single individual or set of
individuals directing the package's architecture for a long period of
time, rather, patches and new modules were accepted in liberally and
we are left with a box full of interesting toys that may or may not
work.
