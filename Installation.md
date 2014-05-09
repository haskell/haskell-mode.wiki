### Get Emacs

You need to get Emacs 23 or newer.

* Ubuntu users can add a PPA for Emacs 24:

        $ sudo add-apt-repository ppa:cassou/emacs
        $ sudo apt-get update
        $ sudo apt-get install emacs24

* On OS X you can install [Emacs for OS X](http://emacsformacosx.com/).

* Windows users can use
  [NTEmacs](http://ntemacs.sourceforge.net/).

### From Github

To get the latest and greatest features as soon as they are pushed,
but at the risk of once in a while experiencing a breakage, pull from
the Github repository:

    $ git clone https://github.com/haskell/haskell-mode.git

You have to build the file `haskell-mode-autoloads.el`:

    $ cd haskell-mode
    $ make
