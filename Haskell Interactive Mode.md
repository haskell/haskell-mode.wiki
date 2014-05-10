Haskell Interactive Mode provides a number of features for projects
and interactive operations.

It launches GHCi as an asynchronous pipe in the background implements
an asynchronous, queued send/receive protocol for communicating with
the process. It also comes with the concept of “sessions” which are
project-specific instances of a REPL and associated Cabal file.

A number of general editing and developing operations are provided
thanks to this.

You can find guides to each use-case below:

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
