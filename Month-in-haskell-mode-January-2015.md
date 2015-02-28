Welcome haskell-mode users,

haskell-mode received a slight uptick in contributions recently. I
took the opportunity to summarize developments that have happened
during last month, that is January 2015.

##  What is haskell-mode?

haskell-mode is a Haskell editing mode for Emacs. haskell-mode is open
source, developed by a group of volunteers. For more information see
https://github.com/haskell/haskell-mode.

## Important developments

Development focused on code refactoring and edge case removal. We
support Emacs 23, Emacs 24 and snapshot version of Emacs 25 and we
have a proof of that in travis builds. Some other obvious issues were
fixed along the way.

## Issues closed
- Syntax highlighting wrong in listish type signature or top-level pattern matching. [#55](https://github.com/haskell/haskell-mode/issues/55)
- Emacs24: haskell-indent-put-region-in-literate [#88](https://github.com/haskell/haskell-mode/issues/88)
- Bang Patterns incorrectly highlit [#147](https://github.com/haskell/haskell-mode/issues/147)
- `haskell-align-imports` doesn't work as advertised [#183](https://github.com/haskell/haskell-mode/issues/183)
- font-lock mode doesn't recognize PackageImports syntax [#184](https://github.com/haskell/haskell-mode/issues/184)
- TAGS file points to hs~ files [#199](https://github.com/haskell/haskell-mode/issues/199)
- Update marmalade [#226](https://github.com/haskell/haskell-mode/issues/226)
- haskell-mode-hook popup upon return [#248](https://github.com/haskell/haskell-mode/issues/248)
- info chapter numbers {7,8} swapped [#262](https://github.com/haskell/haskell-mode/issues/262)
- turn-on-haskell-simple-indent breaks auto-fill-mode for comments [#279](https://github.com/haskell/haskell-mode/issues/279)
- error with latest haskell mode [#392](https://github.com/haskell/haskell-mode/issues/392)
- Does ghci mode recognize cabal sandboxes? [#398](https://github.com/haskell/haskell-mode/issues/398)
- ⧺(U+29FA) not highlighted as operator [#410](https://github.com/haskell/haskell-mode/issues/410)
- Identifiers within backticks not highlighted when prefixed with module name [#438](https://github.com/haskell/haskell-mode/issues/438)

## Merged pull requests
- Proposal - Add haskell-process-wrapper-function [#370](https://github.com/haskell/haskell-mode/pull/370)
- Improve paragraph filling for nested comments. [#387](https://github.com/haskell/haskell-mode/pull/387)
- Jump to next/previous prompt in haskell-interactive-mode [#391](https://github.com/haskell/haskell-mode/pull/391)
- Syntax table entries for non-alphanumeric chars [#412](https://github.com/haskell/haskell-mode/pull/412)
- More precise syntax table entries. [#413](https://github.com/haskell/haskell-mode/pull/413)
- Allow _ (underscore) in module names. [#417](https://github.com/haskell/haskell-mode/pull/417)
- Add haskell-utils-tests.el. [#418](https://github.com/haskell/haskell-mode/pull/418)
- Mark some variables as safe. [#419](https://github.com/haskell/haskell-mode/pull/419)
- Allow _ (underscore) in module names. [#420](https://github.com/haskell/haskell-mode/pull/420)
- Allow _ (underscore) in module names [#421](https://github.com/haskell/haskell-mode/pull/421)
- Add haskell-simple-indent-tests.el. [#422](https://github.com/haskell/haskell-mode/pull/422)
- Add more tests for simple-indent [#424](https://github.com/haskell/haskell-mode/pull/424)
- Support for TABs in simple indent backtab. [#425](https://github.com/haskell/haskell-mode/pull/425)
- Refactor haskell-simple-indent. [#426](https://github.com/haskell/haskell-mode/pull/426)
- Pr haskell info fixes [#427](https://github.com/haskell/haskell-mode/pull/427)
- Generate tags from *.hs, *.lhs and *.hsc only. [#428](https://github.com/haskell/haskell-mode/pull/428)
- Keep point in haskell-simple-indent. [#430](https://github.com/haskell/haskell-mode/pull/430)
- Implement haskell-comment-function. [#431](https://github.com/haskell/haskell-mode/pull/431)
- Improve docs for haskell-simple-indent. [#434](https://github.com/haskell/haskell-mode/pull/434)
- Add PackageImports syntax to font-lock. [#436](https://github.com/haskell/haskell-mode/pull/436)
- Special case bang pattern for font-lock. [#437](https://github.com/haskell/haskell-mode/pull/437)
- Add haskell-indent-tests.el. [#439](https://github.com/haskell/haskell-mode/pull/439)
- M-q fix and tests [#441](https://github.com/haskell/haskell-mode/pull/441)
- Operator `M.v` font lock. [#442](https://github.com/haskell/haskell-mode/pull/442)
- Allow module name completion in import statements [#443](https://github.com/haskell/haskell-mode/pull/443)
- Resurrect Emacs23 support [#445](https://github.com/haskell/haskell-mode/pull/445)
- Use setq in place of setq-local for indent-tabs-mode. [#446](https://github.com/haskell/haskell-mode/pull/446)
- Fix testing [#448](https://github.com/haskell/haskell-mode/pull/448)
- Better Emacs23 support with warnings and errors [#449](https://github.com/haskell/haskell-mode/pull/449)
- Pr font lock 1 [#451](https://github.com/haskell/haskell-mode/pull/451)
- Cleanup following #449 [#452](https://github.com/haskell/haskell-mode/pull/452)

## Active contributors

Chris Done,
Fanael Linithien,
Gracjan Polak,
Kirill Ignatiev,
Markus Hauck,
Steve Purcell

## Contributing

haskell-mode needs valunteers like any other open source project.
For more information see:

https://github.com/haskell/haskell-mode/blob/master/CONTRIBUTING.md

Thanks!
