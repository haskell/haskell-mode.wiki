Put `:set +c` in your `.ghci` or run it in the REPL. Then use these keybindings:

``` haskell
(define-key interactive-haskell-mode-map (kbd "M-.") 'haskell-mode-goto-loc)
(define-key interactive-haskell-mode-map (kbd "C-c C-t") 'haskell-mode-show-type-at)
```

You have to load the module before it works, after that it will remember for the current GHCi session.