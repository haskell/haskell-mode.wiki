### Setup

Make sure to install hasktags.

    $ cabal install hasktags

Then add the customization variable to enable tags generation on save:

``` lisp
(custom-set-variables
  '(haskell-tags-on-save t))
```

And make sure `hasktags` is in your [[PATH]] which Emacs can see.

### Generating tags

Now, every time you run `save-buffer` (`C-x C-s`), there is a hook
that will run and generate Emacs
[tags](https://www.gnu.org/software/emacs/manual/html_node/emacs/Tags.html)
for the whole project directory. The resulting file will be called
`TAGS`.

**WARNING**: You should be careful that your project root isn't your
home directory or something, otherwise it will traverse all the way
down and take an impossibly long time.

### Jumping to tags

Bind the following keybinding:

``` lisp
(define-key haskell-mode-map (kbd "M-.") 'haskell-mode-tag-find)
```

To jump to the location of the top-level identifier at point, run

    M-x haskell-mode-tag-find

or `M-.`.

### Troubleshooting tags

Sometimes a `TAGS` file is deleted (by you or some other
process). Emacs will complain that it doesn't exist anymore. To
resolve this simply run the following:

    M-x tags-reset-tags-tables

And you're done!
