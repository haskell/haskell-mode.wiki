This is a package for developing Haskell in Emacs. It features a wide
a range of tooling, from basic editing to building packages and
interactive evaluation.

[All wiki pages →](wiki/_pages)

### Manual

* [[Installation]]
* Display
  * [[Syntax highlighting]]
  * [[Speedbar]]
* Editing
  * [[Indentation]]
  * [[Import management]]
  * [[Module templates]]
  * [[Autoformatting]]
* [[Interaction]]
  * [[Haskell Interactive Mode]]
    * [[Setup|Haskell Interactive Mode Setup]]
    * [[Tags/go to definition|Haskell Interactive Mode Tags]]
    * [[Sessions|Haskell Interactive Mode Sessions]]
    * [[Compiling|Haskell Interactive Mode Compiling]]
      * [[Load into GHCi|Haskell Interactive Mode Compiling#load-into-ghci]]
      * [[Build the Cabal project|Haskell Interactive Mode Compiling#build-the-cabal-project]]
      * [[Reloading modules|Haskell Interactive Mode Compiling#reloading-modules]]
      * [[Auto-removing imports|Haskell Interactive Mode Compiling#auto-removing-imports]]
      * [[Auto-adding of modules to import|Haskell Interactive Mode Compiling#auto-adding-of-modules-to-import]]
      * [[Auto-adding of extensions|Haskell Interactive Mode Compiling#auto-adding-of-extensions]]
      * [[Orphan instances|Haskell Interactive Mode Compiling#orphan-instances]]
      * [[Auto-adding of dependencies|Haskell Interactive Mode Compiling#auto-adding-of-dependencies]]
    * [[REPL|Haskell Interactive Mode REPL]]
    * [[Querying|Haskell Interactive Mode Querying]]
    * [[Cabal integration|Haskell Interactive Mode Cabal integration]]
    * [[Debugger|Haskell Interactive Mode Debugger]]
  * [[Inferior Haskell Mode]]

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
