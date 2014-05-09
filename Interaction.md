Interaction modes are used for all sorts of things by asking some
external process that knows about Haskell (e.g. GHCi) for info or
making it do things.

It's recommended that you use [[Haskell Interactive Mode]], but it's
still possible to use the old mode. It's worth being aware of the
differences and why there are two.

* [[Haskell Interactive Mode]]
* [[Inferior Haskell Mode]] (deprecated)

Haskell Interactive Mode is the most recent approach, which is an
entirely fresh mode built from scratch. It launches GHCi as an
asynchronous pipe in the background implements an asynchronous, queued
send/receive protocol for communicating with the process. This means
it is very easy to use it programmatically without worrying about
other tools or queued commands conflicting with it. Thus, this mode is
more extensible and has lots more stuff in it. It also comes with the
concept of “sessions” which are project-specific instances of a REPL
and associated Cabal file.

Inferior Haskell Mode came first, and is based upon comint. Only one
REPL is loaded per Emacs session, and the commands it supports are
limited. It communicates with the Hugs/GHCi REPL and prints everything
sent/received. This is now being deprecated in favour of Haskell
Interactive Mode.
