The most straight-forward way to get setup with Interactive Mode is to
bind the right keybindings and set some customizations. This page
contains a good base setup.

### Customizations

This enables some handy and benign features.

``` haskell
(custom-set-variables
  '(haskell-process-suggest-remove-import-lines t)
  '(haskell-process-auto-import-loaded-modules t)
  '(haskell-process-log t)
  '(haskell-tags-on-save t))
```

Enabling [[Haskell Interactive Mode Tags|tags generation]] on save is
optional, you can remove that line if you want. But it's a handy
feature, if you decide to use it, make sure to do:

    $ cabal install hasktags

And make sure `hasktags` is in your PATH which Emacs can see.

### Bindings

#### Haskell-mode bindings

This gives the basic ways to start a session. In a Haskell buffer:

* Run <code>C-`</code> to make a REPL open, this will create a
  session, start GHCi, and open the REPL.
* Or: run `C-c C-l` to load the file. This will first try to start a
  session as the previous command does.
* Or: run any command which requires a running session. It will always
  prompt to create one if there isn't one already for the current project.

``` lisp
(define-key haskell-mode-map (kbd "C-c C-l") 'haskell-process-load-or-reload)
(define-key haskell-mode-map (kbd "C-`") 'haskell-interactive-bring)
(define-key haskell-mode-map (kbd "C-c C-t") 'haskell-process-do-type)
(define-key haskell-mode-map (kbd "C-c C-i") 'haskell-process-do-info)
(define-key haskell-mode-map (kbd "C-c C-c") 'haskell-process-cabal-build)
(define-key haskell-mode-map (kbd "C-c C-k") 'haskell-interactive-mode-clear)
(define-key haskell-mode-map (kbd "C-c c") 'haskell-process-cabal)
```

#### Cabal-mode bindings

The below commands pretty much match the ones above, but are handy to
have in cabal-mode, too:

``` lisp
(define-key haskell-cabal-mode-map (kbd "C-`") 'haskell-interactive-bring)
(define-key haskell-cabal-mode-map (kbd "C-c C-k") 'haskell-interactive-mode-clear)
(define-key haskell-cabal-mode-map (kbd "C-c C-c") 'haskell-process-cabal-build)
(define-key haskell-cabal-mode-map (kbd "C-c c") 'haskell-process-cabal)
```

### All done!

You're all done and ready to go! But wait!

There're a bunch more features to this mode and for which you might
want to add configurations and keybindings. So it is suggested that
once you've setup and played with the above, you continue reading what
other features are available in the [[Haskell Interactive Mode]]
documentation.
