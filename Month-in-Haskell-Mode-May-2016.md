Welcome Haskell Mode users,

Haskell Mode progress report for May 2016 ([online](https://github.com/haskell/haskell-mode/wiki/Month-in-Haskell-Mode-May-2016)). [Reddit discussion on /r/haskell](https://www.reddit.com/r/haskell/comments/4mi06y/month_in_haskell_mode_may_2016/).

For previous issue see [April 2016](https://github.com/haskell/haskell-mode/wiki/Month-in-Haskell-Mode-April-2016).

### What is Haskell Mode?

Haskell Mode is an umbrella project for multiple Emacs tools for
efficient Haskell development. Haskell Mode is an open source project
developed by a group of volunteers constantly looking for
contributions. For more information how to help see
https://github.com/haskell/haskell-mode.

### Important developments

LiquidHaskell has its own face. Underscore stopped being a word char
and is a symbol char making word based navigation easier. Electric
indent behavior was added to comma, semicolon and all three kinds of
closing parentheses. TAGS support works even if interactive session is
not used.

There were also elisp code quality improvements, basically an elisp
linter. There is an automated coding convention checkers that
understand lisp code structure and warns against most common
issues. There is also brand new functionality for mocking external
executables and testing interactions.

### Issues closed in May
- GHCi multiline prompt (`:set prompt2`) support [#915](https://github.com/haskell/haskell-mode/issues/915)
- Remove Unicode input method [#938](https://github.com/haskell/haskell-mode/issues/938)
- Implement nice font-lock for LiquidHaskell [#1005](https://github.com/haskell/haskell-mode/issues/1005)
- Support indentation for Utrecht style (prefixed) commas [#1091](https://github.com/haskell/haskell-mode/issues/1091)
- Implement electric comma, semicolon, etc [#1133](https://github.com/haskell/haskell-mode/issues/1133)
- Enable jump to tag without activating a session [#1180](https://github.com/haskell/haskell-mode/issues/1180)
- Invent a way to test external programs integration [#1206](https://github.com/haskell/haskell-mode/issues/1206)
- Focus issues when ghc process dies [#1272](https://github.com/haskell/haskell-mode/issues/1272)
- Make documentation deploy deploy to proper branch [#1282](https://github.com/haskell/haskell-mode/issues/1282)
- Unused lexical variables (Lexical Binding) [#1294](https://github.com/haskell/haskell-mode/issues/1294)
- Build failure on first run [#1301](https://github.com/haskell/haskell-mode/issues/1301)
- Apostrophe is not highlighted as part of identifier in definition [#1303](https://github.com/haskell/haskell-mode/issues/1303)
- pop-tag-mark doesn't return if haskell-mode-find-def succeeds [#1311](https://github.com/haskell/haskell-mode/issues/1311)
- Emacs 25+, scan-sexp with standard syntax table causes infloop in syntax propertize [#1315](https://github.com/haskell/haskell-mode/issues/1315)
- Unexpected character class of underscore [#1318](https://github.com/haskell/haskell-mode/issues/1318)
- What is the recommended way to unbind `;` in `haskell-indentation-mode-map` [#1320](https://github.com/haskell/haskell-mode/issues/1320)
- haskell-doc messages obscured by "async" messages [#1327](https://github.com/haskell/haskell-mode/issues/1327)
- Function name with proceeding the underline sign is not highlighted. [#1342](https://github.com/haskell/haskell-mode/issues/1342)
- Build problems on cygwin + win emacs 24.5.1 [#1343](https://github.com/haskell/haskell-mode/issues/1343)
- font-lock mode hangs with unbalanced left-parenthesis in type signature near top of long file [#1344](https://github.com/haskell/haskell-mode/issues/1344)

### Pull requests merged in May
- Implement electric characters [#1302](https://github.com/haskell/haskell-mode/pull/1302)
- Fix logic for running cabal directly. [#1306](https://github.com/haskell/haskell-mode/pull/1306)
- Autoload haskell-completions-completion-at-point [#1307](https://github.com/haskell/haskell-mode/pull/1307)
- Don't message when EMACS shell variable is void [#1308](https://github.com/haskell/haskell-mode/pull/1308)
- Put cursor in the echo area at prompt restart [#1309](https://github.com/haskell/haskell-mode/pull/1309)
- Silence possible messages from modes [#1310](https://github.com/haskell/haskell-mode/pull/1310)
- Remove unreachable clause in indentation [#1314](https://github.com/haskell/haskell-mode/pull/1314)
- Update xref-push-marker-stack [#1316](https://github.com/haskell/haskell-mode/pull/1316)
- Improve manual deployment script [#1317](https://github.com/haskell/haskell-mode/pull/1317)
- Enable adaptive-fill-mode [#1319](https://github.com/haskell/haskell-mode/pull/1319)
- Add LiquidHaskell annotation highlight [#1321](https://github.com/haskell/haskell-mode/pull/1321)
- Set syntax class underscore to symbol constituent [#1322](https://github.com/haskell/haskell-mode/pull/1322)
- Add automated coding conventions checking [#1324](https://github.com/haskell/haskell-mode/pull/1324)
- Fix spurious uses of message [#1325](https://github.com/haskell/haskell-mode/pull/1325)
- Fix typo in haskell-process-get-type [#1329](https://github.com/haskell/haskell-mode/pull/1329)
- Fallback to tags if there is no haskell-session [#1330](https://github.com/haskell/haskell-mode/pull/1330)
- Improve external tool testing [#1331](https://github.com/haskell/haskell-mode/pull/1331)
- Hardcode haskell-ghc-supported-extensions/options [#1334](https://github.com/haskell/haskell-mode/pull/1334)
- Going forward defun should go to end of defun [#1335](https://github.com/haskell/haskell-mode/pull/1335)
- Added font lock tests for pattern synonyms (for #1313) [#1337](https://github.com/haskell/haskell-mode/pull/1337)
- prompt2 support and multi-line [#1341](https://github.com/haskell/haskell-mode/pull/1341)
- Properly detect underscore and apostrophe in declarations [#1345](https://github.com/haskell/haskell-mode/pull/1345)
- Track parens ourselves in type highlight [#1346](https://github.com/haskell/haskell-mode/pull/1346)

### Contributors active in May
Alexey Shmalko,
Czipperz,
Daniel Bergey,
Fice T,
Gracjan Polak,
Michael Alan Dorman,
Remy Goldschmidt

### Contributing

Haskell Mode needs volunteers like any other open source project.
For more information see:

https://github.com/haskell/haskell-mode/wiki

Also drop by our IRC channel: #haskell-emacs at irc.freenode.net.

Thanks!
