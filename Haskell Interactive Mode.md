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
  * [[Auto-removing imports|Haskell Interactive Mode Compiling#auto-removing-imports]]
  * [[Auto-adding of modules to import|Haskell Interactive Mode Compiling#auto-adding-of-modules-to-import]]
  * [[Auto-adding of extensions|Haskell Interactive Mode Compiling#auto-adding-of-extensions]]
  * [[Orphan instances|Haskell Interactive Mode Compiling#orphan-instances]]
  * [[Auto-adding of dependencies|Haskell Interactive Mode Compiling#auto-adding-of-dependencies]]
* [[REPL|Haskell Interactive Mode REPL]]
* [[Querying|Haskell Interactive Mode Querying]]
* [[Cabal integration|Haskell Interactive Mode Cabal integration]]
* [[Debugger|Haskell Interactive Mode Debugger]]
