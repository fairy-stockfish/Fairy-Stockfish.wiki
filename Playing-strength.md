## Overview
Fairy-Stockfish outperforms most chess variant engines, except for variants where many highly specialized engines exist (e.g., Shogi), and is the strongest engine in a variety of variants such as Janggi, Sittuyin, Capablanca chess, etc. For some variants NNUE networks are available that can further improve playing strength, see the [patreon page](https://www.patreon.com/ianfab) and [this spreadsheet](https://docs.google.com/spreadsheets/d/1fgGvBKleUOI1wZZbiNhpT98qhQ7mYuQ5kar1lTQ9g3w/edit?usp=sharing). All statements below however refer to usage with the built-in classical handcrafted evaluation, i.e., without NNUE.

### Chess
For standard chess, functionality is almost identical with [official](https://github.com/official-stockfish/Stockfish) or [multi-variant Stockfish](https://github.com/ddugovic/Stockfish), but the slowdown (>2x) due to overhead for fairy pieces and variants leads to >100 Elo weaker performance.

### Lichess variants
For the [variants supported by lichess](https://lichess.org/variant) and multi-variant Stockfish (Crazyhouse, antichess, 3check, etc.), playing strength is on par (+-200 Elo) with multi-variant Stockfish, and above other variant engines.

### Fairy chess variants
For chess variants with fairy pieces (e.g., shatranj, makruk, sittuyin, etc.), playing strength is above all other known multi-variant engines (e.g., Sjaak II, FairyMax, Nebiyu) and at least on par with the best (non-Stockfish) engines in the respective variant, e.g., Bilis (makruk) or Shokidoki (minishogi), except for Shogi and Xiangqi, see below.

### Janggi
For Janggi the playing strength of Fairy-Stockfish seems to be at least on par with professional players as well as strong engines (such as Janggidosa), see e.g. https://www.youtube.com/playlist?list=PLGE6rVolMRXZwprT9CQYz3CAvU2Y5zNnj.

### Xiangqi
Playing strength in Xiangqi is slightly above the level of Elephant Eye and Cyclone 0.55, at least on master level.

### Shogi
In shogi, playing strength is more than 1000 Elo below top engines using NNUE evaluation (such as YaneuraOu or apery using elmo evaluation), since it uses a simple handcrafted evaluation. Its playing strength in the [shogi engine rating list](https://www.qhapaq.org/shogi/) ([old](http://www.uuunuuun.com/english)) should be around 2600. Compared to human players it should be on top amateur to professional level. In shogi variants (minishogi, euroshogi, etc.), it seems to be the strongest available engine, e.g., winning the [11th UEC cup in minishogi](http://minerva.cs.uec.ac.jp/~uec55shogi/wiki.cgi?page=%C2%E811%B2%F3UEC%C7%D5+in+GAT%A3%B5%B8%DE%BE%AD%B4%FD%C2%E7%B2%F1), and is able to practically [solve small-sized shogi variants](https://github.com/ianfab/Fairy-Stockfish/wiki/Solved-games) such as dobutsu, micro, and kyoto shogi.

## Compared to engine opponents
When no statistical uncertainty is specified, the estimate is derived from very few games (<100).

### Normal version
|  variant | relative elo | reference engine  |
|---|---|---|
| chess  | [-154.70 +-14.7](http://www.variantfishtest.org:6543/tests/view/5f8fec3a6e23db221d9e932d)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | [-114.45 +-22.5](http://www.variantfishtest.org:6543/tests/view/5f8fec306e23db221d9e932b)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| giveaway  | [+106.39 +-20.5](http://www.variantfishtest.org:6543/tests/view/5f8fec256e23db221d9e9329)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| 3check  | [-69.71 +-21.7](http://www.variantfishtest.org:6543/tests/view/5f8fec526e23db221d9e9333)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| king of the hill  | [-127.36 +-22.0](http://www.variantfishtest.org:6543/tests/view/5f8fec456e23db221d9e932f)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| racing kings  | [-81.37 +-17.4](http://www.variantfishtest.org:6543/tests/view/5f8fec4b6e23db221d9e9331)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| horde  | [-223.94 +-26.1](http://www.variantfishtest.org:6543/tests/view/5f92afa56e23db221d9e935e)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
|   |   |   |
| losers  | [+53.58 +-21.0](http://www.variantfishtest.org:6543/tests/view/5f91af886e23db221d9e9337)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| extinction  | [+515.19 +-50.7](http://www.variantfishtest.org:6543/tests/view/5e87aed16e23db4f73614b7e) | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| placement  | [+748.80 +-68.8](http://www.variantfishtest.org:6543/tests/view/5daff2676e23db1ffe4a2651) | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| seirawan  | [-109.83 +-19.4](http://www.variantfishtest.org:6543/tests/view/5f5d0de36e23db221d9e9177) | [Seirawan-Stockfish](https://github.com/ianfab/Seirawan-Stockfish)  |
| shatranj  | [-0.69 +-12.4](http://www.variantfishtest.org:6543/tests/view/5f5d0d936e23db221d9e9175) | [Shatranj-Stockfish](https://github.com/ianfab/Shatranj-Stockfish)  |
| makruk  | [+230.16 +-16.7](http://www.variantfishtest.org:6543/tests/view/5f5d0def6e23db221d9e9179)  | [Makruk-Stockfish](https://github.com/ianfab/Makruk-Stockfish)  |
|   |   |   |
| makruk  | +300 +-100  | [Bilis v1.0](https://sites.google.com/site/deuteriumengine/files/makruk)  |
| makruk  | +400 +-100  | [NebiyuChess 1.45](https://sites.google.com/site/dshawul/home)  |
| makruk  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| shatranj  | >+400  | [Tiyaga v1.0](https://sites.google.com/site/deuteriumengine/files/shatranj)  |
| shatranj  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| shatranj  | >+400  | [NebiyuChess 1.45](https://sites.google.com/site/dshawul/home)  |
| ASEAN  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| sittuyin  | >+400 | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| shatar  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| losalamos  | +600  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| losalamos  | +700  | [NebiyuAlien 1.45](https://sites.google.com/site/dshawul/home)  |
|   |   |   |
| minishogi  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| minishogi  | +400   | [Crazywa](http://hgm.nubati.net/cgi-bin/gitweb.cgi?p=crazywa.git;a=summary)  |
| minishogi  | +250  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
| minishogi  | +250  | [Lima v2-00](https://sites.google.com/site/deuteriumengine/files/shogi-5x5)  |
| minishogi  | +200  | [Lima v4](https://sites.google.com/view/minishogi/engines/lima)  |
| euroshogi  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| euroshogi  | +400  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
|   |   |   |
| breakthrough  | >+400  | [GameMaster 2.0](https://dke.maastrichtuniversity.nl/m.winands/loa/download.html)  |

### Large-board version
For variants that are also supported by the normal version (i.e., variants on boards <= 8x8), using the version for large boards decreases playing strength by 50-200 Elo due to lower speed and a few functional differences. Playing strength estimates for variants with large boards are given below.

|  variant | relative elo | reference engine  |
|---|---|---|
| xiangqi  | +100 | [Cyclone 0.55](http://www.xqbase.com/league/xqcyclone.htm)
| xiangqi  | +100 | [Elephant Eye 3.31](https://github.com/xqbase/eleeye)
| xiangqi  | +300  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| xiangqi  | >+500 | [MaxQi](http://home.hccnet.nl/h.g.muller/XQmaxqi.html)
| shogi  | <-1000 | [YaneuraOu](https://github.com/yaneurao/YaneuraOu) using [elmo](https://drive.google.com/file/d/0B0XpI3oPiCmFalVGclpIZjBmdGs/view)
| shogi  | <-1000 | [apery](https://github.com/HiraokaTakuya/apery) using [elmo](https://drive.google.com/file/d/0B0XpI3oPiCmFalVGclpIZjBmdGs/view)
| shogi  | -400 | [apery wcsc26](https://github.com/HiraokaTakuya/apery/releases)
| shogi  | 0 | [Gikou 2 D9](https://github.com/gikou-official/Gikou) |
| shogi  | +300 | [apery (no eval file)](https://github.com/HiraokaTakuya/apery) |
| shogi  | +300  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
| shogi  | >+400  | [Crazywa](http://hgm.nubati.net/cgi-bin/gitweb.cgi?p=crazywa.git;a=summary)  |
| shogi  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| capablanca  | +700  | [NebiyuChess 1.45](https://sites.google.com/site/dshawul/home)  |
| capablanca  | +700  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |

## Compared to human opponents
Below is a list of mostly rough estimates about the playing strength compared to human level. Feel free to update this table if you have some information about a variant.

|  variant | level  |
|---|---|
| chess | superhuman |
| crazyhouse | superhuman |
| janggi | superhuman |
| xiangqi | master/grandmaster |
| shogi | master/professional |
| minishogi | superhuman |
| makruk | grandmaster/superhuman |
| breakthrough | master? |