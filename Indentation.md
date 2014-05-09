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
so that indentations can be set and deleted as if they were real tabs.
To enable one of these three mutually exclusive indentation schemes,
you just need call one (and only one!) of the `turn-on-*` commands
while in the buffer you want the indentation scheme to be activated
for. Its source can be browsed
[here](https://github.com/haskell/haskell-mode/blob/master/haskell-indentation.el).

The recommended way is to add one of `turn-on-*` commands to
haskell-mode-hook. This can be done either by using M-x
customize-variable `<RET>` haskell-mode-hook which provides a convenient
user interface or by adding one of the following three lines to your
`.emacs` file:

* `(add-hook 'haskell-mode-hook 'turn-on-haskell-simple-indent)`
* `(add-hook 'haskell-mode-hook 'turn-on-haskell-indent)`
* `(add-hook 'haskell-mode-hook 'turn-on-haskell-indentation)`

Another alternative is to install
[structured-haskell-mode](https://github.com/chrisdone/structured-haskell-mode).
