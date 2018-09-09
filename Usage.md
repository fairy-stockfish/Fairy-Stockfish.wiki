### Command line
Fairy-Stockfish supports the [UCI](http://wbec-ridderkerk.nl/html/UCIProtocol.html) and [USI](http://hgm.nubati.net/usi.html) protocol. A variant can be selected via the `UCI_Variant` option.

### XBoard/WinBoard
For usage with [XBoard/WinBoard](http://hgm.nubati.net), currently a [modified UCI2WB adapter](https://github.com/ianfab/uci2wb) needs to be used in order to properly parse the long list of supported variants. Variants with custom boards (e.g., board size other than 8x8, or drop rules) can currently only be played when using Fairy-Stockfish as the second engine and the first engine has to define the board. _Preliminary support for the setup of custom boards can be tested using experimental branches of [Fairy-Stockfish](https://github.com/ianfab/Fairy-Stockfish/tree/uci2wb) and [UCI2WB](https://github.com/ianfab/uci2wb/tree/setup2)_ (tested with minishogi and los alamos).

### Cutechess
[Cutechess](https://github.com/cutechess/cutechess) supports almost all of the variants supported by Fairy-Stockfish, except for Shogi variants.

### PyChess
[PyChess](http://pychess.org/download/) also supports some of the variants, including Crazyhouse, Losers, Giveaway, Three-check, King of the Hill, ASEAN, and Makruk. 