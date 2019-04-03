## General
Due to the less specialized (more generic) search, evaluation, and move generation code, this fork usually has a slightly lower performance compared to Stockfish forks specialized for certain (sets of) variants. The Elo differences are in the range of +400 to -400 Elo. However, it outperforms almost all chess variant engines that are not derived from Stockfish, usually even by a margin of several hundred Elo.

### Chess
For standard chess, functionality is almost identical with [official](https://github.com/official-stockfish/Stockfish) or [multi-variant Stockfish](https://github.com/ddugovic/Stockfish), but the slowdown (1.5-2x) due to overhead for fairy pieces and variants leads to around 100 Elo weaker performance.

### Popular/lichess variants
For variants that are also supported by multi-variant Stockfish (Crazyhouse, antichess, 3check, etc.), playing strength usually is 100-500 Elo below multi-variant Stockfish, but above other variant engines.

### Fairy chess variants
For chess variants with fairy pieces (e.g., shatranj, makruk, sittuyin, etc.), playing strength is above all other known multi-variant engines (e.g., Sjaak II, FairyMax, Nebiyu) and at least on par with the best (non-Stockfish) engines in the respective variant, e.g., Bilis (makruk) or Shokidoki (minishogi).

### Shogi
In shogi, playing strength is above Shokidoki, but more than 1000 Elo below top engines (such as YaneuraOu or apery using elmo evaluation). Its playing strength in the [shogi engine rating list](https://www.qhapaq.org/shogi/) ([old](http://www.uuunuuun.com/english)) should be around 2500. Compared to human players it should be on the level of a strong amateur to weak professional. In shogi variants (minishogi, euroshogi, etc.), however, it seems to be the strongest available engine, e.g., winning the [11th UEC cup in minishogi](http://minerva.cs.uec.ac.jp/~uec55shogi/wiki.cgi?page=%C2%E811%B2%F3UEC%C7%D5+in+GAT%A3%B5%B8%DE%BE%AD%B4%FD%C2%E7%B2%F1).

## Measurements
When no statistical uncertainty is specified, the estimate is derived from very few games (<100).

### Normal version
|  variant | relative elo | reference engine  |
|---|---|---|
| chess  | [-90.59 +-9.7](http://35.161.250.236:6543/tests/view/5c9fa41f6e23db76ed252680)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | [-251.89 +-19.4](http://35.161.250.236:6543/tests/view/5c9fa43e6e23db76ed252683)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | 463.16 +-168.96  | [Imortal v2.0](https://sites.google.com/site/deuteriumengine/files/crazyhouse)  |
| giveaway  | [-437.06 +-26.1](http://35.161.250.236:6543/tests/view/5c9ff7c16e23db76ed252693)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| losers  | [-314.63 +-21.3](http://35.161.250.236:6543/tests/view/5c9ff77c6e23db76ed25268f)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| 3check  | [-179.90 +-17.2](http://35.161.250.236:6543/tests/view/5c8e4c556e23db76ed252619)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| king of the hill  | [-299.97 +-20.0](http://35.161.250.236:6543/tests/view/5c9ff76f6e23db76ed25268d)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| king of the hill  | +600  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| racing kings  | [-339.23 +-20.3](http://35.161.250.236:6543/tests/view/5c9fc2a26e23db76ed25268b)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| horde  | [-472.67 +-31.8](http://35.161.250.236:6543/tests/view/5c73b89b6e23db07348e8722)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| extinction  | [-344.07 +-23.0](http://35.161.250.236:6543/tests/view/5c9fc2956e23db76ed252689)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| loop  | [-253.59 +-19.4](http://35.161.250.236:6543/tests/view/5c76c4c06e23db07348e8743)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| placement  | >+400 | [MV-SF](https://github.com/ddugovic/Stockfish)  |
|   |   |   |
| shatranj  | [-79.53 +-8.1](http://35.161.250.236:6543/tests/view/5c8bb1406e23db76ed252602) | [Shatranj-Stockfish](https://github.com/ianfab/Shatranj-Stockfish)  |
| shatranj  | >+400  | [Tiyaga v1.0](https://sites.google.com/site/deuteriumengine/files/shatranj)  |
| shatranj  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| shatranj  | >+400  | [NebiyuChess 1.45](https://sites.google.com/site/dshawul/home)  |
| makruk  | 10.43 +-40.39  | [Makruk-Stockfish](https://github.com/ianfab/Makruk-Stockfish)  |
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