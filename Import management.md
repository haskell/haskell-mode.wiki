There are a few functions for managing imports.

### Jump to imports

To jump to your import list, run

    M-x haskell-navigate-imports

It's nicer to have a keybinding to do this, for example:

``` lisp
(define-key haskell-mode-map [f8] 'haskell-navigate-imports)
```

You can hit it repeatedly to jump between groups of imports. It will
cycle.

### Format imports

To generally format (sort, align) your imports, you can run

    M-x haskell-mode-format-imports

Or `C-c C-.`.

### Sort imports

To just sort imports, jump to an import section and run

    M-x haskell-sort-imports

### Align imports

To just align imports, jump to an import section and run

    M-x haskell-align-imports

### Entering imports

If you have [[Haskell Interactive Mode]] enabled and a session open,
you can write

    import

And then hit `SPC` (running `M-x
haskell-mode-contextual-space`) which will prompt a list of all
modules, either installed modules or local project directory
files. Then it'll insert it and then format that module section.
