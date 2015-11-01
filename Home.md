This is a package for developing Haskell in Emacs. It features a wide
a range of tooling, from basic editing to building packages and
interactive evaluation.

Fast links

- [[Month in Haskell Mode]] to know what happened during last full month
- [[Contributing]] gives advice how to start helping out
- [[Writing tests]] is important
- Current [[Project focus]] to understand choices we make
- [[Core Team]] responsibilities and [[Pull request checklist]]
- [[Discussing]] Haskell Mode project
- Meaning of [[Labels]] used on issues
- Haskell Mode tries to deliver [[Complete functionality]]


[All wiki pages →](wiki/_pages)

### Manual

* Display
  * [[Syntax highlighting]]
  * [[Speedbar]]
  * [[Browsing Haddocks]]
* Editing
  * [[Indentation]]
    * [[Basic indentation|Indentation#basic-indentation]]
    * [[Block-based indentation|Indentation#block-based-indentation]]
    * [[Using rectangular region commands|Indentation#using-rectangular-region-commands]]
    * [[Do not use indent-region|Indentation#do-not-use-indent-region]]
    * [[Aligning code|Indentation#aligning-code]]
  * [[Import management]]
    * [[Jump to imports|Import management#jump-to-imports]]
    * [[Format imports|Import management#format-imports]]
    * [[Sort imports|Import management#sort-imports]]
    * [[Align imports|Import management#align-imports]]
    * [[Entering imports|Import management#entering-imports]]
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
      * [[Jumping to compile errors|Haskell Interactive Mode Compiling#jumping-to-compile-errors]]
      * [[Auto-removing imports|Haskell Interactive Mode Compiling#auto-removing-imports]]
      * [[Auto-adding of modules to import|Haskell Interactive Mode Compiling#auto-adding-of-modules-to-import]]
      * [[Auto-adding of extensions|Haskell Interactive Mode Compiling#auto-adding-of-extensions]]
      * [[Orphan instances|Haskell Interactive Mode Compiling#orphan-instances]]
      * [[Auto-adding of dependencies|Haskell Interactive Mode Compiling#auto-adding-of-dependencies]]
    * [[REPL|Haskell Interactive Mode REPL]]
      * [[Bringing the REPL|Haskell Interactive Mode REPL#bringing-the-repl]]
      * [[Evaluating expressions|Haskell Interactive Mode REPL#evaluating-expressions]]
      * [[Type of expressions|Haskell Interactive Mode REPL#type-of-expressions]]
      * [[Printing mode|Haskell Interactive Mode REPL#printing-mode]]
      * [[Presentations|Haskell Interactive Mode REPL#presentations]]
      * [[Auto-completion|Haskell Interactive Mode REPL#auto-completion]]
      * [[History|Haskell Interactive Mode REPL#history]]
      * [[Cancelling commands|Haskell Interactive Mode REPL#cancelling-commands]]
      * [[Clear the REPL|Haskell Interactive Mode REPL#clear-the-repl]]
      * [[Troubleshooting|Haskell Interactive Mode REPL#Troubleshooting]]
    * [[Querying|Haskell Interactive Mode Querying]]
      * [[Get identifer type|Haskell Interactive Mode Querying#get-identifer-type]]
      * [[Insert identifier's type as type signature|Haskell Interactive Mode Querying#insert-identifier's-type-as-type-signature]]
      * [[Get identifier info|Haskell Interactive Mode Querying#get-identifier-info]]
      * [[Presentation mode|Haskell Interactive Mode Querying#presentation-mode]]
      * [[Browse import's module|Haskell Interactive Mode Querying#browse-import's-module]]
    * [[Cabal integration|Haskell Interactive Mode Cabal integration]]
      * [[Cabal building|Haskell Interactive Mode Cabal integration#cabal-building]]
      * [[Arbitrary cabal commands|Haskell Interactive Mode Cabal integration#arbitrary-cabal-commands]]
      * [[Completing cabal commands|Haskell Interactive Mode Cabal integration#completing-cabal-commands]]
    * [[Debugger|Haskell Interactive Mode Debugger]]
      * [[Opening the debug buffer|Haskell Interactive Mode Debugger#opening-the-debug-buffer]]
      * [[Loading modules|Haskell Interactive Mode Debugger#loading-modules]]
      * [[Setting a breakpoint|Haskell Interactive Mode Debugger#setting-a-breakpoint]]
      * [[Start stepping|Haskell Interactive Mode Debugger#start-stepping]]
      * [[Continue stepping|Haskell Interactive Mode Debugger#continue-stepping]]
    * [[Architecture|Haskell Interactive Mode Architecture]]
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
