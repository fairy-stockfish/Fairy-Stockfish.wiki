## CLI and GUIs

### Command line
Fairy-Stockfish supports the [UCI](http://wbec-ridderkerk.nl/html/UCIProtocol.html) and [USI](http://hgm.nubati.net/usi.html) protocol. A variant can be selected via the `UCI_Variant` option.

### XBoard/WinBoard
For usage with [XBoard/WinBoard](http://hgm.nubati.net), currently a [modified UCI2WB adapter](https://github.com/ianfab/uci2wb) needs to be used in order to properly parse the long list of supported variants. Variants with custom boards (e.g., board sizes other than 8x8 or with drop rules) should also work, but there might be a few exceptions (in which case the variant can only be played when using Fairy-Stockfish as the second engine and the first engine has to define the board).

### Cutechess
[Cutechess](https://github.com/cutechess/cutechess) supports almost all of the variants supported by Fairy-Stockfish, except for Shogi variants.

### PyChess
[PyChess](http://pychess.org/download/) also supports some of the variants, including Crazyhouse, Losers, Giveaway, Three-check, King of the Hill, ASEAN, Makruk, and Sittuyin.

### gShogi
Fairy-Stockfish can be used in [gShogi](http://johncheetham.com/projects/gshogi/) to play Shogi by adding it as a USI engine. Just make sure in the engine configuration that the option `UCI_Variant` is set to `shogi`.

## UCI Options
The most relevant UCI options that are added or changed compared to official Stockfish are:
- **UCI_Variant** is the most important option, since it allows to set the variant that is going to be played. Most GUIs for chess variants set this option automatically if you select a variant in the GUI, but in case of usage via CLI or via Shogi GUIs the option needs to be set manually.
- **UCI_Chess960** is used as a universal flag to switch between Chess960-style shuffling variants (such as Crazyhouse960, S-Chess960/2880, Capablanca Random Chess, etc.) and the respective normal variant. For variants without castling, this option does not have any effect.
- **Protocol** can be used to switch between dialects of the UCI protocol, namely UCI and USI (for Shogi). This option is automatically set to the respective protocol if a GUI starts communication with the "uci" or "usi" command (as required by the protocols).