There a few ways GHCi lets you query information about your code.

## Get identifer type

To print the type of the top-level identifier at point in the REPL and
in the message buffer, run the following command:

    M-x haskell-process-do-type

or `C-c C-t`.

## Insert identifier's type as type signature

To print the type of the top-level identifier at point, run the
following command:

    C-u M-x haskell-process-do-type

or `C-u C-c C-t`.

## Get identifier info

To print the info of the identifier at point, run the following
command:

    M-x haskell-process-do-info

or `C-c C-i`.

## Browse import's module

To print all exported identifiers of the module imported by the import
line at point, run the following command:

    M-x haskell-process-do-info

or `C-c C-i`. It will print all exports by running `:browse
The.Module` in the GHCi process.
