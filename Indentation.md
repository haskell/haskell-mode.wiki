### Basic indentation

Haskell mode includes three different indentation minor modes with
different trade-offs:

* **haskell-simple-indent**: A very simple indentation scheme; In this
scheme, `<TAB>` will now move the cursor to the next indent point in
the previous non-blank line. An indent point is a non-whitespace
character following whitespace. Its source can be browsed
[here](https://github.com/haskell/haskell-mode/blob/master/haskell-simple-indent.el).

* **haskell-indent**: Intelligent semi-automatic indentation for
Haskell's layout rule. The basic idea is to have `<TAB>` cycle through
possibilities indentation points based on some clever heuristics.  The
rationale and the implementation principles are described in more
detail in the article Dynamic tabbing for automatic indentation with
the layout rule published in the Journal of Functional Programming 8.5
(1998). Its source can be browsed
[here](https://github.com/haskell/haskell-mode/blob/master/haskell-indent.el).

* **haskell-indentation**: Improved variation of
turn-on-haskell-indent indentation mode. Rebinds `<RET>` and `<DEL>`,
so that indentations can be set and deleted as if they were real tabs.  This indentation mode provides ability to render indent stops as `_` overlays by customizing option `haskell-indentation-show-indentations`, also there is option `haskell-indentation-show-indentations-after-eol`.  However, in most cases occurs overlay clashing with other modes, that why both options are disabled by default.
Source of `haskell-indentation` can be browsed [here](https://github.com/haskell/haskell-mode/blob/master/haskell-indentation.el).

To enable one of these three mutually exclusive indentation schemes,
you just need call one (and only one!) of the `turn-on-*` commands
while in the buffer you want the indentation scheme to be activated
for.

The recommended way is to add one of `turn-on-*` commands to
haskell-mode-hook. This can be done either by using `M-x
customize-variable <RET> haskell-mode-hook` which provides a convenient
user interface or by adding one of the following three lines to your
`.emacs` file:

``` lisp
(add-hook 'haskell-mode-hook 'turn-on-haskell-simple-indent)
(add-hook 'haskell-mode-hook 'turn-on-haskell-indent)
(add-hook 'haskell-mode-hook 'turn-on-haskell-indentation)
```

Now you can use the `TAB` key to indent code.

#### Indentation with tabs, not spaces

Some projects require indenting code with tabs and forbid indenting it with spaces.  For hacking on such projects, check out [haskell-tab-indent-mode](https://spwhitton.name/tech/code/haskell-tab-indent/).

### Block-based indentation

By inserting the key bindings for C-, and C-. (these bindings are
convenient on keyboard layouts where <,> and <.> are adjacent keys) as
shown below you can interactively de/indent either the following
nested block or, if a region is active while in Transient Mark Mode
(see Disabled Transient Mark), de/indent the active region.

By using a numeric prefix argument (see Prefix Command Arguments) you
can modify the shift-amount; for instance, C-u C-, increases
indentation by 4 characters at once.

``` lisp
(eval-after-load "haskell-mode"
  '(progn
     (define-key haskell-mode-map (kbd "C-,") 'haskell-move-nested-left)
     (define-key haskell-mode-map (kbd "C-.") 'haskell-move-nested-right)))
```

### Using rectangular region commands

Emacs has a set of commands which operate on the region as if it were
rectangular. This turns out to be extremely useful when dealing with
whitespace sensitive languages.

* `C-x r o` is "Open Rectangle". It will shift any text within the
rectangle to the right side. Also see:

* `C-x r t` is "String Rectangle". It will replace any text within the
rectangle with the given string on all
the lines in the region. If comment-region didn't already exist, you
could use this instead, for example.

* `C-x r d` is "Delete Rectangle". It will delete the contents of the
rectangle and move anything on the right over.

* `C-x r r` is "Copy Rectangle to Register". It will prompt you for a
register number so it can save it for later.

* `C-x r g` is "Insert register". This will insert the contents of the
given register, overwriting whatever happens to be within the target
rectangle. (So make room)

* `C-x r k` is "Kill rectangle". Delete rectangle and save contents for:

* `C-x r y` is "Yank rectangle". This will insert the contents of the last
killed rectangle.

As with all Emacs modifier combos, you can type `C-x r C-h` to find out
what keys are bound beginning with the `C-x r` prefix.

### Do not use indent-region

Using indent-region is generally a bad idea on Haskell code, because
it would need to know which of the tab-cycle stops you wish to choose
for each line. The innermost one is chosen in each case, which often
results in unusable code. Moral: just don't use indent-region with
haskell-mode.

### Aligning code

Select a region you want to align text within, M-x align-regexp, and type a regexp representing the alignment delimiter.

For example, I often line up my Haddock comments:

``` haskell
f :: a -- ^ does a
  -> Foo b -- ^ and b
  -> c -- ^ to c
```

Select the region, and let the regexp be: --

``` haskell
f :: a     -- ^ does a
  -> Foo b -- ^ and b
  -> c     -- ^ to c
```

Of course, this works for just about anything. Personally, I've
globally bound it to `C-x a r`:

``` lisp
(global-set-key (kbd "C-x a r") 'align-regexp)
```

Note that you can also just use the rules below for telling the aligner about
Haskell. Once you evaluate this, you can just use M-x align,
which I like to bind to `M-[`.


``` lisp
(add-to-list 'align-rules-list
             '(haskell-types
               (regexp . "\\(\\s-+\\)\\(::\\|∷\\)\\s-+")
               (modes quote (haskell-mode literate-haskell-mode))))
(add-to-list 'align-rules-list
             '(haskell-assignment
               (regexp . "\\(\\s-+\\)=\\s-+")
               (modes quote (haskell-mode literate-haskell-mode))))
(add-to-list 'align-rules-list
             '(haskell-arrows
               (regexp . "\\(\\s-+\\)\\(->\\|→\\)\\s-+")
               (modes quote (haskell-mode literate-haskell-mode))))
(add-to-list 'align-rules-list
             '(haskell-left-arrows
               (regexp . "\\(\\s-+\\)\\(<-\\|←\\)\\s-+")
               (modes quote (haskell-mode literate-haskell-mode))))
```

### Structured indentation

Another alternative is to install
[structured-haskell-mode](https://github.com/chrisdone/structured-haskell-mode),
which indents code by parsing the code with a full Haskell parser and
deciding where to indent based on that.