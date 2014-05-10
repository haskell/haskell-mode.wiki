There is limited support for debugging in
GHCi. [[Haskell Interactive Mode]] provides an interface for
interacting with this.

### Opening the debug buffer

To open the debug buffer run the following command from any buffer
associated with a session:

    M-x haskell-debug

It will open a buffer that looks like this:

    Debugging haskell

    You have to load a module to start debugging.

    g - refresh

    Modules

    No loaded modules.

### Loading modules

To debug anything you need to load something into GHCi. Switch to a
normal file, for example:

``` haskell
main = do putStrLn "Hello!"
          putStrLn "World"
```

and load it into GHCi (`C-c C-l`). Now when you hit `g`
(to refresh) in the debugging buffer, you'll see something like:

    Debugging haskell

    b - breakpoint, g - refresh

    Context

    Not debugging right now.

    Breakpoints

    No active breakpoints.

    Modules

    Main - hello.hs

### Setting a breakpoint

To set a breakpoint hit `b` in the debugger buffer. It will prompt for
a name. Enter `main` and hit `RET`.

Now the buffer will look like this:

    Debugging haskell

    s - step into an expression, b - breakpoint
    d - delete breakpoint, g - refresh

    Context

    Not debugging right now.

    Breakpoints

    0 - Main (1:8)

    Modules

    Main - hello.hs

### Start stepping

Hit `s` to step through an expression: it will prompt for an
expression to evaluate and step through. Enter `main` and hit
`RET`. Now the buffer will look like this:

    Debugging haskell

    s - step into an expression, b - breakpoint
    d - delete breakpoint, a - abandon context, c - continue
    p - previous step, n - next step
    g - refresh

    Context

    main - hello.hs (stopped)

    do putStrLn "Hello!"
       putStrLn "World"

    _result :: IO () = _

       1 do putStrLn "Hello!" putStrLn "World"

    Breakpoints

    0 - Main (1:8)

    Modules

    Main - hello.hs

What we see here is the current expression being evaluated:

``` haskell
do putStrLn "Hello!"
   putStrLn "World"
```

And we see the type of it:

``` haskell
_result :: IO () = _
```

And we see a backtrace of steps so far:

``` haskell
1 do putStrLn "Hello!" putStrLn "World"
```

### Continue stepping

To continue stepping, just hit `s` again. Now the context will change
to:

    main - hello.hs (stopped)

    putStrLn "Hello!"

    _result :: IO () = _

       1 do putStrLn "Hello!" putStrLn "World"

Hitting `s` once more, we see the context change to:


    putStrLn "World"

    _result :: IO () = _

       2 putStrLn "Hello!"
       1 do putStrLn "Hello!" putStrLn "World"

Finally hitting `s` again will say "Computation finished". Hitting `s`
a final time will change the display back to:

    Debugging haskell

    s - step into an expression, b - breakpoint
    d - delete breakpoint, g - refresh

    Context

    Finished debugging.

       2 putStrLn "Hello!"
       1 do putStrLn "Hello!" putStrLn "World"

    Breakpoints

    1 - Main (1:8)

    Modules

    Main - hello.hs

And you're done debugging.
