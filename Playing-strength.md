## Overview
Fairy-Stockfish outperforms most chess variant engines that are not derived from Stockfish, except for variants where many highly specialized engines exist (e.g., Shogi), and is the strongest engine in a variety of variants such as Makruk, Minishogi, Capablanca chess, etc. Due to the less specialized (more generic) search, evaluation, and move generation code, this fork usually has a slightly lower performance compared to Stockfish forks specialized for certain variants.

### Chess
For standard chess, functionality is almost identical with [official](https://github.com/official-stockfish/Stockfish) or [multi-variant Stockfish](https://github.com/ddugovic/Stockfish), but the slowdown (1.5-2x) due to overhead for fairy pieces and variants leads to around 100 Elo weaker performance.

### Popular/lichess variants
For variants that are also supported by multi-variant Stockfish (Crazyhouse, antichess, 3check, etc.), playing strength usually is 100-400 Elo below multi-variant Stockfish, but above other variant engines.

### Fairy chess variants
For chess variants with fairy pieces (e.g., shatranj, makruk, sittuyin, etc.), playing strength is above all other known multi-variant engines (e.g., Sjaak II, FairyMax, Nebiyu) and at least on par with the best (non-Stockfish) engines in the respective variant, e.g., Bilis (makruk) or Shokidoki (minishogi).

### Shogi
In shogi, playing strength is above Shokidoki, but more than 1000 Elo below top engines (such as YaneuraOu or apery using elmo evaluation). Its playing strength in the [shogi engine rating list](https://www.qhapaq.org/shogi/) ([old](http://www.uuunuuun.com/english)) should be around 2500. Compared to human players it should be on the level of a strong amateur to weak professional. In shogi variants (minishogi, euroshogi, etc.), however, it seems to be the strongest available engine, e.g., winning the [11th UEC cup in minishogi](http://minerva.cs.uec.ac.jp/~uec55shogi/wiki.cgi?page=%C2%E811%B2%F3UEC%C7%D5+in+GAT%A3%B5%B8%DE%BE%AD%B4%FD%C2%E7%B2%F1), and is able to practically solve small-sized shogi variants such as dobutsu, micro, and kyoto shogi.

## Compared to human opponents
In chess, the levels used below would correspond to:
expert: 2000+,
master: 2200+,
elite: 2500+,
superhuman: 2800+

|  variant | level  |
|---|---|
| chess | superhuman |
| crazyhouse | superhuman |
| shogi | master |


## Compared to engine opponents
When no statistical uncertainty is specified, the estimate is derived from very few games (<100).

### Normal version
|  variant | relative elo | reference engine  |
|---|---|---|
| chess  | [-110.79 +-9.9](http://35.161.250.236:6543/tests/view/5d4db90d6e23db34f4206d70)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | [-247.41 +-19.1](http://35.161.250.236:6543/tests/view/5d4ddae56e23db34f4206d76)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | 463.16 +-168.96  | [Imortal v2.0](https://sites.google.com/site/deuteriumengine/files/crazyhouse)  |
| giveaway  | [-377.87 +-22.9](http://35.161.250.236:6543/tests/view/5d4ddafc6e23db34f4206d78)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| losers  | [-267.87 +-19.6](http://35.161.250.236:6543/tests/view/5d4ddb446e23db34f4206d82)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| 3check  | [-161.49 +-16.7](http://35.161.250.236:6543/tests/view/5d4ddb386e23db34f4206d80)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| king of the hill  | [-353.22 +-22.6](http://35.161.250.236:6543/tests/view/5d4ddb1a6e23db34f4206d7c)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| king of the hill  | +600  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| racing kings  | [-263.42 +-16.3](http://35.161.250.236:6543/tests/view/5d4ddb2c6e23db34f4206d7e)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| horde  | [-365.88 +-24.5](http://35.161.250.236:6543/tests/view/5d4ddb0a6e23db34f4206d7a)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| extinction  | [-390.06 +-25.5](http://35.161.250.236:6543/tests/view/5d4ddb596e23db34f4206d84)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| loop  | [-257.59 +-19.5](http://35.161.250.236:6543/tests/view/5d51dfe66e23db34f4206d8a)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| placement  | [+682.85 +-56.2](http://35.161.250.236:6543/tests/view/5d59466c6e23db247f6b64f7) | [MV-SF](https://github.com/ddugovic/Stockfish)  |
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

