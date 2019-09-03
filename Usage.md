## Online
### Pychess-variants
On [Pychess-variants](https://pychess-variants.herokuapp.com/) you can play various chess variants against Fairy-Stockfish, e.g., Shogi, Makruk, and more.

## GUIs

### XBoard/WinBoard
For usage with [XBoard/WinBoard](http://hgm.nubati.net), currently a [modified UCI2WB adapter](https://github.com/ianfab/uci2wb) needs to be used in order to properly parse the long list of supported variants. Variants with custom boards (e.g., board sizes other than 8x8 or with drop rules) should also work, but there might be a few exceptions (in which case the variant can only be played when using Fairy-Stockfish as the second engine and the first engine has to define the board).

### Cutechess
[Cutechess](https://github.com/cutechess/cutechess) supports almost all of the variants supported by Fairy-Stockfish, except for Shogi variants.

### PyChess
[PyChess](http://pychess.org/download/) also supports some of the variants, including Crazyhouse, Losers, Giveaway, Three-check, King of the Hill, ASEAN, Makruk, and Sittuyin.

### gShogi
Fairy-Stockfish can be used in [gShogi](http://johncheetham.com/projects/gshogi/) to play Shogi by adding it as a USI engine. Just make sure in the engine configuration that the option `UCI_Variant` is set to `shogi`. It should work similarly for other Shogi GUIs supporting USI engines.

## CLI & API
### Command line
Fairy-Stockfish supports the [UCI](http://wbec-ridderkerk.nl/html/UCIProtocol.html) and [USI](http://hgm.nubati.net/usi.html) protocol. A variant can be selected via the `UCI_Variant` option.

### Python wrapper
A [python wrapper](https://pypi.org/project/pyffish/) is maintained at  https://github.com/gbtami/Fairy-Stockfish.