Inferior Haskell Mode is defined in the following module:

* [inf-haskell](https://github.com/haskell/haskell-mode/blob/master/inf-haskell.el)

It is a mode derived from comint-mode which provides interaction with
a Haskell REPL. The REPL can be either Hugs or GHCi.

Add the following so that keybindings are activated for using this interaction mode:

``` lisp
(add-hook 'haskell-mode-hook 'inf-haskell-mode)
```

You can configure whether to launch Hugs or GHCi by running

    M-x customize-variable haskell-program-name

## Compile and load a module

To load and compile a file, run the following command:

    M-x inferior-haskell-load-file

or `C-c C-l`.

The file associated with the current Haskell buffer will be loaded
into Haskell.

## Get identifer type

To print the type of the top-level identifier at point, run the
following command:

    M-x inferior-haskell-type

or `C-c C-t`.

## Get identifier info

To print the info of the identifier at point, run the following
command:

    M-x inferior-haskell-info

or `C-c C-i`.

## Find definition

Sometimes you just need to find the source of a function, or datatype,
or class, or type synonym etc. to see how it works, and this function
lets you do just that. Unfortunately, it won't work on the standard
lib modules or anything that isn't 'local' to your project.

To jump to the definition of an identifier, run:

    M-x inferior-haskell-info

or `C-c M-.`.
