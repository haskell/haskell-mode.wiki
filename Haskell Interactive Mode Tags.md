Make sure to install hasktags.

    $ cabal install hasktags

Then add the customization variable to enable tags generation on save:

``` haskell
(custom-set-variables
  '(haskell-tags-on-save t))
```

And make sure `hasktags` is in your [[PATH]] which Emacs can see.

Now, every time you run `save-buffer` (`C-x C-s`), there is a hook
that will run and generate Emacs
[tags](https://www.gnu.org/software/emacs/manual/html_node/emacs/Tags.html)
for the whole project directory.

**WARNING**: You should be careful that your project root isn't your
home directory or something, otherwise it will traverse all the way
down and take an impossibly long time.
