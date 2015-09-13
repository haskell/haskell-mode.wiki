## Pull request checklist

Related page [[How to merge]].

Haskell Mode is a mature project that requires high quality engineering and adherence to project process. We strive to deliver working solution, well written documentation while keeping maintenance cost feasible for an all-volunteer effort project.

Note that we especially do NOT expected first time contributors to know about this checklist upfront. We are grateful for their pull requests and we are resolved to help them with their pull request by politely pointing out specific items to fix.

Person merging a pull request is responsible to go through this **checklist before merging** a pull request.

1. Project scope and focus
  1. Code will not be a maintenance burden on the Haskell Mode community
  2. Code falls into project scope
  3. Functionality is sufficiently general to serve many users
2. Engineering quality
  1. New functionality is reflected in unit test cases (as separate commits)
  2. There is an ERT test case for every modified function
  3. [TravisCI](https://travis-ci.org/haskell/haskell-mode) has run and is green
  4. Indentation and style mimics surrounding code (does not stand out) and follows Emacs Lisp practice
3. User guidelines, manual and documentation quality
  1. Functionality is properly described in `haskell-mode.texi`
  2. There is a sensible docstring for everything and reflects current semantics
  3. `defcustom`s docstring references functions where it is used
  4. `defun`s docstring references related functions, modes and `defcustom`s it depends on
2. Pull request structure
  1. Commit messages roughly follow [A Note About Git Commit Messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
  2. Commits are split in semantic parts, one commit per semantic change
  3. Tests are in a separate commit
  4. Documentation changes are in a separate commit
  5. Pull request is cleanly rebased over current master branch and does not have fixup commits

**Important**: It is a discretion of [[Core Team]] to forgo some of items on this list provided it better serves current [[Project focus]]. Symmetrically it might be beneficial to impose additional requirements on case by case basis.
