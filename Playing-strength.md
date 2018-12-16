## General
Due to the less specialized (more generic) search, evaluation, and move generation code, this fork usually has a lower performance compared to Stockfish forks specialized for certain (sets of) variants. The Elo differences are in the range of 0 to 500 Elo. However, it outperforms most chess variant engines that are not derived from Stockfish, usually by a margin of several hundred Elo.

### Chess
For standard chess, functionality is almost identical with [official](https://github.com/official-stockfish/Stockfish) or [multi-variant Stockfish](https://github.com/ddugovic/Stockfish), but the slowdown (2-3x) due to overhead for fairy pieces and variants leads to 150-200 Elo weaker performance.

### Popular/lichess variants
For variants that are also supported by multi-variant Stockfish (Crazyhouse, antichess, 3check, etc.), playing strength usually is 300-400 Elo below multi-variant Stockfish, but mostly above all other variant engines.

### Fairy chess variants
For most fairy chess variants (e.g., shatranj, makruk, sittuyin, etc.), the playing strength is above most other engines (e.g., Sjaak II, FairyMax) and usually at least on par with the best engines in the respective variant, e.g., Shokidoki (minishogi).

### Shogi
In shogi, playing strength is above Shokidoki, but more than 500 Elo below top engines. It takes at least rook odds for Fairy-Stockfish to have an even match against apery using elmo evaluation. In shogi variants (minishogi, euroshogi, judkins shogi), however, it seems to be among the strongest available engines.

## Measurements
When no statistical uncertainty is specified, the estimate is derived from very few games (<100).

### Normal version
|  variant | relative elo | reference engine  |
|---|---|---|
| chess  | [-141.44 +-15.5](http://35.161.250.236:6543/tests/view/5beb49906e23db7639060c87)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | [-518.96 +-51.3](http://35.161.250.236:6543/tests/view/5beb5cd46e23db7639060c8a)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| giveaway  | [-481.10 +-45.0](http://35.161.250.236:6543/tests/view/5bebe7046e23db7639060c8e)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| losers  | [-399.81 +-37.2](http://35.161.250.236:6543/tests/view/5bebe7266e23db7639060c92)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| 3check  | [-348.60 +-32.8](http://35.161.250.236:6543/tests/view/5bebe7316e23db7639060c94)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| king of the hill  | [-356.21 +-32.2](http://35.161.250.236:6543/tests/view/5bebe7456e23db7639060c96)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| racing kings  | [-425.46 +-34.0](http://35.161.250.236:6543/tests/view/5beb5d186e23db7639060c8c)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| extinction  | [-388.56 +-36.2](http://35.161.250.236:6543/tests/view/5bebe71e6e23db7639060c90)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
|   |   |   |
| placement  | >+400 | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| shatranj  | [-371.33 +-24.7](http://35.161.250.236:6543/tests/view/5bad0d5d6e23db0fbab0dde7) | [Shatranj-Stockfish](https://github.com/ianfab/Shatranj-Stockfish)  |
| makruk  | -200  | [Makruk-Stockfish](https://github.com/ianfab/Makruk-Stockfish)  |
| ASEAN  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| sittuyin  | >+400 | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| shatar  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| losalamos  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| minishogi  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| minishogi  | +400   | [Crazywa](http://hgm.nubati.net/cgi-bin/gitweb.cgi?p=crazywa.git;a=summary)  |
| minishogi  | +200  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
| euroshogi  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| euroshogi  | +400  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
|   |   |   |
| breakthrough  | >+400  | [GameMaster 2.0](https://dke.maastrichtuniversity.nl/m.winands/loa/download.html)  |

### Large-board version
For variants that are also supported by the normal version (i.e., variants on boards <= 8x8), using the version for large boards decreases playing strength by 50-250 Elo due to lower speed and a few functional differences. Playing strength estimates for variants with large boards are given below.

|  variant | relative elo | reference engine  |
|---|---|---|
| shogi  | <-600 | [YaneuraOu](https://github.com/yaneurao/YaneuraOu) (using [elmo](https://drive.google.com/file/d/0B0XpI3oPiCmFalVGclpIZjBmdGs/view))
| shogi  | <-500 | [apery](https://github.com/HiraokaTakuya/apery) (using [elmo](https://drive.google.com/file/d/0B0XpI3oPiCmFalVGclpIZjBmdGs/view))
| shogi  | <-400  | [Bonanza](http://hgm.nubati.net/bonanza.html) ([for Linux](https://github.com/ianfab/bonanza))  |
| shogi  | +200  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
| shogi  | >+400  | [Crazywa](http://hgm.nubati.net/cgi-bin/gitweb.cgi?p=crazywa.git;a=summary)  |
| shogi  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| capablanca  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| courier  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |