## Online
### Pychess-variants
On [Pychess-variants](https://pychess-variants.herokuapp.com/) you can play various chess variants against Fairy-Stockfish, e.g., Shogi, Makruk, and more.

## GUIs

### XBoard/WinBoard
For usage with [WinBoard](http://hgm.nubati.net), it is recommended to use the [WinBoard version with enlarged buffer size](http://hgm.nubati.net/WinBoard-AA.zip) that is able to process long variant lists, since [otherwise WinBoard might crash](http://talkchess.com/forum3/viewtopic.php?f=2&t=72152&start=30#p816859). For XBoard you can use a [modified UCI2WB adapter](https://github.com/ianfab/uci2wb) to properly parse the long variant list.

Variants with custom boards (e.g., board sizes other than 8x8 or with drop rules) should also work, but there are some exceptions in which case the variant can only be played when using Fairy-Stockfish as the second engine and the first engine has to define the board.

### Cutechess
[Cutechess](https://github.com/cutechess/cutechess) supports almost all of the variants supported by Fairy-Stockfish, except for Shogi variants. It is very well suited for playing games (engine/human), but analysis functionality is very limited.

### PyChess
[PyChess](http://pychess.org/download/) also supports some of the variants, including Crazyhouse, Losers, Giveaway, Three-check, King of the Hill, ASEAN, Makruk, and Sittuyin.

### gShogi
Fairy-Stockfish can be used in [gShogi](http://johncheetham.com/projects/gshogi/) to play Shogi by adding it as a USI engine. Just make sure in the engine configuration that the option `UCI_Variant` is set to `shogi`. It should work similarly for other Shogi GUIs supporting USI engines.

## CLI & API
### Command line
Fairy-Stockfish supports the [UCI](http://wbec-ridderkerk.nl/html/UCIProtocol.html) and [USI](http://hgm.nubati.net/usi.html) protocol. A variant can be selected via the `UCI_Variant` option.

### Python wrapper
A [python wrapper](https://pypi.org/project/pyffish/) is maintained at  https://github.com/gbtami/Fairy-Stockfish.