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

### Jumping to compile errors

You can use the standard compile error navigation function:

* <code>C-x `</code> — jump to the next error.

Or you can move your cursor to an error in the REPL and hit `RET` to
jump to it.

### Auto-removing imports

If the customization variable
`haskell-process-suggest-remove-import-lines` is enabled.

``` lisp
(custom-set-variables
  '(haskell-process-suggest-remove-import-lines t))
```

Building and loading modules which output warnings like,

    Warning: The import of `Control.Monad' is redundant
      except perhaps to import instances from `Control.Monad'
    To import instances alone, use: import Control.Monad()

will prompt the user with

> The import line `Control.Monad' is redundant. Remove? (y, n, c: comment out)

If you answer

   * `y`: it will delete the import, but leave the empty line
     remaining (this avoids messing with line positions in subsequent
     error messages).
   * `n`: it will leave the import.
   * `c`: it will comment out the import (this is handy for when you
     just want to temporarily hide an import).

### Auto-adding of modules to import

Enable the customization variable
`haskell-process-suggest-hoogle-imports`.

``` lisp
(custom-set-variables
  '(haskell-process-suggest-hoogle-imports t))
```

Whenever GHC says something is not in scope, it will hoogle that
symbol. If there are results, it will prompt to add one of the modules
from Hoogle's results.

You need to make sure you've generated your Hoogle database properly.

### Auto-adding of extensions

It you use an extension which is not enabled, GHC will often inform
you. For example, if you write:

``` haskell
newtype X a = X (IO a)
  deriving (Monad)
```

Then you'll see a message like:

    x.hs:13:13: Can't make a derived instance of `Monad X': …
          `Monad' is not a derivable class
          Try -XGeneralizedNewtypeDeriving for GHC's newtype-deriving extension
        In the newtype declaration for `X'

This `-XFoo` pattern will be picked up and you will be prompted:

> Add `{-# LANGUAGE GeneralizedNewtypeDeriving #-}` to the top of the
> file? (y or n)

If you answer `y`, it will temporarily jump to the buffer and it to
the top of the file.

### Orphan instances

If GHC complains about orphan instances, you usually are doing it
intentionally, so it prompts to add `-fno-warn-orphans` to the top of
the file with an `OPTIONS` pragma.

### Auto-adding of dependencies

When doing a build, you will sometimes get a message from GHC like:

    src/ACE/Tokenizer.hs:11:18: Could not find module `Data.Attoparsec.Text' …
        It is a member of the hidden package `attoparsec-0.11.1.0'.

This message contains all the necessary information to add this to
your .cabal file, so you will be prompted to add it to your .cabal
file:

    Add `attoparsec' to ace.cabal? (y or n)  y

If you hit `y`, it will prompt with this:

    attoparsec >= 0.11.1.0

Which you can edit (e.g. do some PVP decision or remove constraints
entirely), and then it will open up your .cabal file and go through
each section:

    Add to library? (y or n)  y

This will add it to the top of the `build-depends` field in your
library section. If you have any executables, it will go through each
of those, prompting, too.

Now you can rebuild with `C-c C-c` again.
