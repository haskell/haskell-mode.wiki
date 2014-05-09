Once a [[session has been started|Haskell Interactive Mode Sessions]],
there are a bunch of ways to compile Haskell modules. This page covers
a few of them.

### Load into GHCi

To compile and load a Haskell module into GHCi, run the following

    M-x haskell-process-load

Or `C-c C-l`. You'll see any compile errors in the REPL window.

### Build the Cabal project

To compile the whole Cabal project, run the following

    M-x haskell-process-cabal-build

Or `C-c C-c`. You'll see any compile errors in the REPL window.

### Reloading modules

To reload the current module, even when you're in other modules, you
can run

    C-u M-x haskell-process-load-or-reload

Or `C-u C-c C-l`. It will now reload that module whenever you run `C-c
C-l` in the future from whatever module you're in. To disable this
mode, just run `C-u C-c C-l` again.
