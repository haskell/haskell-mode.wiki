When GHCi has been launched, it works on a read-eval-print basis. So
you will be presented with the prompt:

    The lambdas must flow.
    Changed directory: /path/to/your/project/
    λ>

### Bringing the REPL

If you don't know where the REPL buffer is, you can always bring it
with:

    M-x haskell-interactive-bring

Or <code>C-`</code>, if you used the bindings in
[[the setup|Haskell Interactive Mode Setup]].

### Evaluating expressions

To evaluate expressions, simply type one out and hit `RET`.

    λ> 123
    123

### Type of expressions

You can use normal `:t` which is part of GHCi to get the type of
something:

    λ> :t id
    id :: a -> a

But you can also just write out the value directly,

    λ> id
    id :: a -> a

and because there's no `Show` instance for `(a -> a)`. This would
normally yield a compile error:

    No instance for (Show (a0 -> a0))
      arising from a use of `print'
    Possible fix: add an instance declaration for (Show (a0 -> a0))
    In a stmt of an interactive GHCi command: print it

It will run `:t id` in the background and print out the result. The
same is true for ambiguous things:

    λ> :t read "a"
    read "a" :: Read a => a

Because this would normally be an ambiguous constraint:

    Ambiguous type variable `a0' in the constraint:
      (Read a0) arising from a use of `read'
    Probable fix: add a type signature that fixes these type variable(s)
    In the expression: read \"a\"
    In an equation for `it': it = read \"a\"

Which is less useful than just printing the type out.

You can disable this behaviour by disabling the customization option:

``` lisp
(custom-set-variables
  '(haskell-interactive-types-for-show-ambiguous nil))
```

### Printing mode

You can choose between printing modes used for the results of
evaluating expressions. To do that, configure the variable
`haskell-interactive-mode-eval-mode`. Example:

``` lisp
(setq haskell-interactive-mode-eval-mode 'haskell-mode)
```

A handy function you can use is:

``` lisp
(defun haskell-interactive-toggle-print-mode ()
  (interactive)
  (setq haskell-interactive-mode-eval-mode
        (intern
         (ido-completing-read "Eval result mode: "
                              '("fundamental-mode"
                                "haskell-mode"
                                "espresso-mode"
                                "ghc-core-mode"
                                "org-mode")))))
```

(Add whichever modes you want to use.)

And then run

    M-x haskell-interactive-toggle-print-mode

Or `C-c C-v`:

``` lisp
(define-key haskell-interactive-mode-map (kbd "C-c C-v") 'haskell-interactive-toggle-print-mode)
```

There you can choose `haskell-mode`, for example, to pretty print the
output as Haskell.

### Presentations

If you have the `present` package installed, you can use the following
syntax to print anything which is an instance of `Data`:

    λ> :present 123
    123

It will print data structures lazily:

    λ> :present [1..]
    [1
    ,[Integer]]

It shows types when there is an unevaluated field in a
constructor. You can click the `[Integer]` or press `RET` on it to
expand further:

    λ> :present [1..]
    [1
    ,2
    ,[Integer]]

Etc. Remember: this only works for instances of `Data.Data.Data`.

### Auto-completion

If you have GHC version 7.8 and above (or ghci-ng) you can use the
`TAB` key to auto complete symbols. Underneath, it uses the
`:complete` command which was added to GHC from 7.8 onwards.

### History

A history is maintained for the duration of the REPL buffer. To go up
and down in the history, run `M-p` for previous and `M-n` for next.

### Cancelling commands

To cancel a running REPL command, run the following:

    C-c C-c

### Clear the REPL

Run `C-c C-k` to clear the REPL.


### Trick: Put Interactive REPL in Separate Frame
The following ```create-haskell-interactive-frame``` is a quick hack to move the repl to a separate frame, for those that want a more predictable layout of windows in Emacs.

```elisp 
(defun create-unfocused-frame ()
  (let*
    ((prv (window-frame))
     (created (make-frame)))
    (select-frame-set-input-focus prv) created))

(defun create-haskell-interactive-frame ()
  (interactive)
  (haskell-interactive-bring)
  (create-unfocused-frame)
  (delete-window))

```


### Troubleshooting

If the REPL ever goes funny, you can clear the command queue via:

    M-x haskell-process-clear

Alternatively, you can just restart the process:

    M-x haskell-process-restart

You can also switch to the buffer `*haskell-process-log*`, which can
be enabled and disabled with the customization variable
`haskell-process-log`, to see what the cause of your troubles are.

If the process fails and nothing unusual is in the process log, the following command can dump the `haskell-process` state:

    M-: (haskell-process)

The output can be copied from the `*Messages*` buffer.