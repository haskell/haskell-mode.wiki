### Get Emacs

You need to get Emacs 23 or newer.

* Ubuntu users can add a PPA for Emacs 24:

        $ sudo add-apt-repository ppa:cassou/emacs
        $ sudo apt-get update
        $ sudo apt-get install emacs24

* On OS X you can install [Emacs for OS X](http://emacsformacosx.com/).

* Windows users can use
  [NTEmacs](http://ntemacs.sourceforge.net/).

### Get haskell-mode

#### From Github

To get the latest and greatest features as soon as they are pushed,
but at the risk of once in a while experiencing a breakage, pull from
the Github repository:

    $ git clone https://github.com/haskell/haskell-mode.git

You have to build the file `haskell-mode-autoloads.el`:

    $ cd haskell-mode
    $ make EMACS=/path/to/your/emacs

Then in your `.emacs` or your `init.el` file, whichever you prefer,
you should enter:

    (add-to-list 'load-path "/path/to/haskell-mode/")
    (load "haskell-mode-autoloads.el")

Now haskell-mode is installed in your Emacs. You now probably want to
[[choose an indentation style|Indentation]].

#### From package manager

Debian and Ubuntu users can install like this:

    $ apt-get install haskell-mode

But be warned, the version will be really old and lame. You now
probably want to [[choose an indentation style|Indentation]].

#### From Marmalade

Marmalade hosts
[a fairly regular (monthly) release](http://marmalade-repo.org/packages/haskell-mode).

    M-x package-install haskell-mode

You now probably want to
[[choose an indentation style|Indentation]].

#### From MELPA

MELPA is a package host for Emacs that updates packages with every
commit to the development repo of that package. Install the
[haskell-mode recipe](http://melpa.milkbox.net/#/haskell-mode).

You now probably want to [[choose an indentation style|Indentation]].
