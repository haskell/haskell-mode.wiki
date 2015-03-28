## Ideas for haskell-mode projects

`haskell-mode` could use a lot of help to make Haskell in Emacs experience exceptional. This page lists ideas what to hack on. Visit us on #haskell-emacs on irc.freenode.net to have more info.

Some of these descriptions are more specific, some more vague. Treat it as a source of inspiration. For a better specified task list see [`nice-task` label in github issues](https://github.com/haskell/haskell-mode/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Anice-task).

**minor modes on/off:** There are plenty of minor modes defined here. Some of those have broken enable/disable logic. Task: fix it.

**document hooks in modes:** Some Emacsen (Aquamacs) just refuse to show documentation for `-hook` variables. Task: Move such documentation to mode description.

**haskell-mode.texi cleanup:**
`haskell-mode.texi` provides a nice introduction to haskell-mode. There are sections that are missing or outdated. Task: go over `haskell-mode.texi` and improve, improve, improve.

**haskell-mode.texi as html:**
`haskell-mode.texi` used to be published as github pages at http://haskell.github.io/haskell-mode. Task: improve this functionality.

**font-lock regression test suite:**
Haskell has grown as language since its inception, that includes lexical and syntactical structure. Task: create a testsuite for `font-lock` that ensures that every syntactical edge case of Haskell is properly colorized. That includes illegal source code.

**haskell-indentation regression test suite:**
`haskell-indentation` has the ambition to become an obvious choice for indentation for Haskell, so obvious in fact that question of indentation is never asked again. Task: improve upon already existing `haskell-indentation-tests`, write more tests, add edge cases. 

**haskell-doc.el cleanup:**
`haskell-doc.el` uses Info markers inside code. This is currently unused as we lost ability to automatically extract what is in there. Task: manually go over this file, copy what is useful to `haskell-mode.texi`, remove markers.

**beginning-of-defun, end-of-defun:** currently those are defined in `haskell-decl-scan-mode`. Task: move those to `haskell-mode`.

**haskell-indentation offsets logic:**
`haskell-indentation` defines a couple of customizable variables for offsets using in indentation. Those should be well documented, tested and in case they are not set they should depend on each other. As basis `c-basic-offset` and friends should be taken. Task: take `haskell-indentation` customizations under control.

**Move functionality from haskell-indent:**
Once glorious `haskell-indent` bitrotted. Still it has functionality not provided by `haskell-indentation` like keybindings for certain syntactical constructs or ability to insert function symbols after a TAB press. Task: recon what is worth saving from `haskell-indent`, generalize to `haskell-mode`.

**Write test suite for interactive modes:**
`haskell-mode` provides means to interact with external processes, like `ghci` to `cabal repl`. It tries to execute commands and parse output. Task: write a test suite that will make sure that many different versions of GHC are equally supported.

**Improve elisp documentation:**
Most of variables and functions have docstrings. Some don't. What is worse some have outdated information. Task: improve docstrings.

**Unify hoogle and hayoo:**
Haskell contextual search provided by hayoo and hoogle currently has duplicate code. Task: Unify, refactor, provide nice interface, write tests.

**Unify bird/tex/latex:** literate haskell makes distinction of particular kinds of literate modes, unnecessary so. In many cases common code could be written that is both more generic and more robust. Task: unify handling of bird/tex literate haskell modes.

