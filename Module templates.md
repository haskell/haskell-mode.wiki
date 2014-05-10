To enable auto-insertion of module templates, enable:

``` lisp
(add-hook 'haskell-mode-hook 'haskell-auto-insert-module-template)
```

When you open a file called Foo.hs, it will auto-insert

``` haskell
-- |

module Foo where
```

And put your cursor in the comment section.
