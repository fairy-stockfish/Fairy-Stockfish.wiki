## Online
### Pychess-variants
On [Pychess-variants](https://pychess-variants.herokuapp.com/) you can play various chess variants against Fairy-Stockfish, e.g., Xiangqi, Shogi, Makruk, and more.

## GUIs

### XBoard/WinBoard
Fairy-Stockfish also supports the CECP/XBoard protocol, so it can easily be used in [XBoard/WinBoard](http://hgm.nubati.net). On Windows, it is recommended to use the [WinBoard version with enlarged buffer size](http://hgm.nubati.net/WinBoard-AA.zip) that is able to process long variant lists, since [otherwise WinBoard might crash](http://talkchess.com/forum3/viewtopic.php?f=2&t=72152&start=30#p816859) when loading the engine.

Steps on Windows:
1. Download the Fairy-Stockfish executable from the [latest release](https://github.com/ianfab/Fairy-Stockfish/releases).
2. Download [WinBoard](http://hgm.nubati.net/WinBoard-AA.zip) and extract the zip archive.
3. Open the Winboard folder and double click the winboard.exe.
4. Click on "Engines>Edit Engine List..."
5. Add one line similar to `"Fairy-SF" -fcp "C:\fairy-stockfish.exe"` (adjust the path to where you put the .exe in step 1). Click on "commit changes" and "OK".
6. Click on "Engines>Load New 1st Engine..." and double click on Fairy-SF.
7. Via "File>New Variant..." you should now be able to select variants supported by Fairy-Stockfish.

In releases up to 10.3, Fairy-Stockfish does not support the XBoard protocol, so a [UCI2WB adapter](https://github.com/ianfab/uci2wb) needs to be used.

Variants with custom boards (e.g., board sizes other than 8x8 or with drop rules) should also work, but there are some exceptions in which case the variant can only be played when using Fairy-Stockfish as the second engine and the first engine has to define the board.

### Cutechess
[Cutechess](https://github.com/cutechess/cutechess) supports almost all of the built-in variants supported by Fairy-Stockfish, except for Shogi variants. It is very well suited for playing games (engine/human), but analysis functionality is very limited.

Engines can be added via "Tools>Settings". Select the "Engines" tab, click on "+" and select the engine executable via the "Browse" dialog.

### PyChess
[PyChess](http://pychess.org/download/) also supports some of the variants, including Crazyhouse, Losers, Giveaway, Three-check, King of the Hill, ASEAN, Makruk, and Sittuyin.

### gShogi
Fairy-Stockfish can be used in [gShogi](http://johncheetham.com/projects/gshogi/) and other USI compatible GUIs to play Shogi by adding it as a USI engine. Just make sure in the engine configuration that the options `Protocol` and `UCI_Variant` are set to their defaults, namely `usi` and `shogi`, respectively.

## CLI & API
### Command line
Fairy-Stockfish supports the [UCI](http://wbec-ridderkerk.nl/html/UCIProtocol.html), [UCCI](http://www.xqbase.com/protocol/cchess_ucci.htm), [USI](http://hgm.nubati.net/usi.html), and [CECP/XBoard](https://www.gnu.org/software/xboard/engine-intf.html) protocol. A variant can be selected via the `UCI_Variant` option in UCI/UCCI/USI or with the `variant` command in CECP. For variants that are not supported by any GUI, the CECP protocol is the least verbose for manual use via the command line.

### Python wrapper
A [python wrapper](https://pypi.org/project/pyffish/) is maintained at  https://github.com/gbtami/Fairy-Stockfish.