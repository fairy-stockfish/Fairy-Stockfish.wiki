## Overview
Fairy-Stockfish outperforms most chess variant engines that are not derived from Stockfish, except for variants where many highly specialized engines exist (e.g., Shogi), and is the strongest engine in a variety of variants such as Makruk, Minishogi, Capablanca chess, etc. Due to the less specialized (more generic) search, evaluation, and move generation code, this fork usually has a slightly lower performance compared to Stockfish forks specialized for certain variants.

### Chess
For standard chess, functionality is almost identical with [official](https://github.com/official-stockfish/Stockfish) or [multi-variant Stockfish](https://github.com/ddugovic/Stockfish), but the slowdown (1.5-2x) due to overhead for fairy pieces and variants leads to around 100 Elo weaker performance.

### Lichess variants
For [lichess variants](https://lichess.org/variant) that are also supported by multi-variant Stockfish (Crazyhouse, antichess, 3check, etc.), playing strength usually is 100-300 Elo below multi-variant Stockfish, but above other variant engines.

### Fairy chess variants
For chess variants with fairy pieces (e.g., shatranj, makruk, sittuyin, etc.), playing strength is above all other known multi-variant engines (e.g., Sjaak II, FairyMax, Nebiyu) and at least on par with the best (non-Stockfish) engines in the respective variant, e.g., Bilis (makruk) or Shokidoki (minishogi), except for Shogi and Xiangqi, see below.

### Shogi
In shogi, playing strength is above Sjaak II and Shokidoki, but more than 1000 Elo below top engines (such as YaneuraOu or apery using elmo evaluation). Its playing strength in the [shogi engine rating list](https://www.qhapaq.org/shogi/) ([old](http://www.uuunuuun.com/english)) should be around 2500. Compared to human players it should be on the level of a strong amateur to weak professional. In shogi variants (minishogi, euroshogi, etc.), however, it seems to be the strongest available engine, e.g., winning the [11th UEC cup in minishogi](http://minerva.cs.uec.ac.jp/~uec55shogi/wiki.cgi?page=%C2%E811%B2%F3UEC%C7%D5+in+GAT%A3%B5%B8%DE%BE%AD%B4%FD%C2%E7%B2%F1), and is able to practically solve small-sized shogi variants such as dobutsu, micro, and kyoto shogi.

### Xiangqi
Playing strength in Xiangqi is slightly above the level of Elephant Eye and Cyclone 0.55.

## Compared to engine opponents
When no statistical uncertainty is specified, the estimate is derived from very few games (<100).

### Normal version
|  variant | relative elo | reference engine  |
|---|---|---|
| chess  | [-117.16 +-9.8](http://www.variantfishtest.org:6543/tests/view/5e2e05886e23db46beba4d72)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | [-132.94 +-16.2](http://www.variantfishtest.org:6543/tests/view/5e2e059b6e23db46beba4d75)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | 463.16 +-168.96  | [Imortal v2.0](https://sites.google.com/site/deuteriumengine/files/crazyhouse)  |
| giveaway  | [-190.62 +-16.3](http://www.variantfishtest.org:6543/tests/view/5e2e05a76e23db46beba4d77)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| losers  | [-233.06 +-18.3](http://www.variantfishtest.org:6543/tests/view/5e2e8e586e23db46beba4d7f)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| 3check  | [-149.89 +-16.5](http://www.variantfishtest.org:6543/tests/view/5e2e8e1c6e23db46beba4d7d)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| king of the hill  | [-289.68 +-19.4](http://www.variantfishtest.org:6543/tests/view/5e2e8e0b6e23db46beba4d7b)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| king of the hill  | +600  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| racing kings  | [-223.94 +-15.4](http://www.variantfishtest.org:6543/tests/view/5e2e05bc6e23db46beba4d79)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| horde  | [-353.65 +-23.8](http://www.variantfishtest.org:6543/tests/view/5e2ebe646e23db46beba4d87)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| placement  | [+748.80 +-68.8](http://www.variantfishtest.org:6543/tests/view/5daff2676e23db1ffe4a2651) | [MV-SF](https://github.com/ddugovic/Stockfish)  |
|   |   |   |
| seirawan  | [-161.49 +-14.4](http://35.161.250.236:6543/tests/view/5d4db8c96e23db34f4206d6e) | [Seirawan-Stockfish](https://github.com/ianfab/Seirawan-Stockfish)  |
| shatranj  | [-78.80 +-8.2](http://35.161.250.236:6543/tests/view/5d5bcf626e23db247f6b6516) | [Shatranj-Stockfish](https://github.com/ianfab/Shatranj-Stockfish)  |
| shatranj  | >+400  | [Tiyaga v1.0](https://sites.google.com/site/deuteriumengine/files/shatranj)  |
| shatranj  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| shatranj  | >+400  | [NebiyuChess 1.45](https://sites.google.com/site/dshawul/home)  |
| makruk  | [+42.25 +-7.6](http://35.161.250.236:6543/tests/view/5d5bcf546e23db247f6b6514)  | [Makruk-Stockfish](https://github.com/ianfab/Makruk-Stockfish)  |
| makruk  | +300 +-100  | [Bilis v1.0](https://sites.google.com/site/deuteriumengine/files/makruk)  |
| makruk  | +400 +-100  | [NebiyuChess 1.45](https://sites.google.com/site/dshawul/home)  |
| makruk  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| ASEAN  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| sittuyin  | >+400 | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| shatar  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| losalamos  | +600  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| losalamos  | +700  | [NebiyuAlien 1.45](https://sites.google.com/site/dshawul/home)  |
| pocketknight  | +552.08 +-342.38  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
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
| shogi  | -100 | [Gikou 2 D9](https://github.com/gikou-official/Gikou) |
| shogi  | +100 | [Gikou 2 D8](https://github.com/gikou-official/Gikou) |
| shogi  | +300 | [apery (no eval file)](https://github.com/HiraokaTakuya/apery) |
| shogi  | +300  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
| shogi  | >+400  | [Crazywa](http://hgm.nubati.net/cgi-bin/gitweb.cgi?p=crazywa.git;a=summary)  |
| shogi  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| capablanca  | +700  | [NebiyuChess 1.45](https://sites.google.com/site/dshawul/home)  |
| capablanca  | +700  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| courier  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| embassy  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |

## Compared to human opponents
Below is a list of mostly rough estimates about the playing strength compared to human level. Feel free to update this table if you have some information about a variant.

|  variant | level  |
|---|---|
| chess | superhuman |
| crazyhouse | superhuman |
| xiangqi | master |
| shogi | master |
| minishogi | superhuman |
| makruk | grandmaster/superhuman? |
| breakthrough | master? |