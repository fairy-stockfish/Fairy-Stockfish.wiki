## Overview
Fairy-Stockfish outperforms most chess variant engines, except for variants where many highly specialized engines exist (e.g., Shogi), and is the strongest engine in a large variety of variants such as Janggi, Sittuyin, Capablanca chess, etc. For most of the popular variants NNUE networks are available that can further improve playing strength, see the [list of NNUE networks](https://fairy-stockfish.github.io/nnue/#current-best-nnue-networks). When using NNUE evaluation Fairy-Stockfish plays at a superhuman level in all major regional chess variants, such as Xiangqi, Shogi, Janggi, and Makruk. Even in [user-defined variants](https://github.com/fairy-stockfish/Fairy-Stockfish/wiki/Variant-configuration) the engine has never encountered before Fairy-Stockfish usually plays at master level without any adaptations.

### Chess
For standard chess, functionality is almost identical with [official Stockfish](https://github.com/official-stockfish/Stockfish), but the slowdown (>2x) due to overhead for fairy pieces and variants leads to >100 Elo weaker performance. When using NNUE the speed difference is lower than with classical evaluation, since the variant code has much less impact on NNUE than on classical evaluation. Actually, NNUE evaluation even is faster than classical, which is why Fairy-Stockfish uses pure NNUE instead of hybrid evaluation.

### Lichess variants
For the [variants supported by lichess](https://lichess.org/variant) and multi-variant Stockfish (Crazyhouse, antichess, 3check, etc.), playing strength without NNUE is on par (+-200 Elo) with multi-variant Stockfish, and above other variant engines. Strong NNUE networks are available for all lichess variants and surpass all other engines.

### Fairy chess variants
For chess variants with fairy pieces (e.g., makruk, sittuyin, etc.), playing strength is above all other known multi-variant engines (e.g., Sjaak II, FairyMax, Nebiyu) and at least on par with the best (non-Stockfish) engines in the respective variant, except for Shatranj, Shogi, and Xiangqi, see below.

### Shatranj
When using NNUE evaluation, Fairy-Stockfish plays at a superhuman level. When using the classical evaluation, playing strength is around 230 Elo lower. For the current top specialized shatranj engine, see [Stormphranj](https://github.com/ciekce/stormphranj).

### Shogi
When using NNUE evaluation Fairy-Stockfish plays on superhuman level, at around 3800 in the [shogi engine rating list](https://www.qhapaq.org/shogi/). When using the handcrafted/classical evaluation, playing strength is more than 1000 Elo lower, estimated around 2700. Compared to human players this should be on top amateur to professional level. For the top specialized shogi engine based on Stockfish, see [YaneuraOu](https://github.com/yaneurao/YaneuraOu).

In shogi variants (minishogi, euroshogi, etc.), it seems to be the strongest available engine, e.g., being [3x winner of the UEC cup for Minishogi](https://github.com/fairy-stockfish/Fairy-Stockfish/wiki/Tournament-results). Furthermore, it is able to practically [solve small-sized shogi variants](https://github.com/fairy-stockfish/Fairy-Stockfish/wiki/Solved-games) such as dobutsu, micro, and kyoto shogi.

### Xiangqi
When using NNUE evaluation, Fairy-Stockfish plays Xiangqi at superhuman level and is only a few hundred Elo below spezialized top engines. Using classical evaluation playing strength is slightly above the level of Elephant Eye and Cyclone 0.55, at least on master level. For a Stockfish fork specialized to Xiangqi inspired by Fairy-Stockfish NNUE see [Pikafish](https://github.com/official-pikafish/Pikafish).

### Janggi
With NNUE evaluation Fairy-Stockfish in Janggi is the strongest available engine and also stronger than pro players. Without NNUE playing strength still is at least on par with professional players as well as strong engines (such as Janggidosa), see e.g. https://www.youtube.com/playlist?list=PLGE6rVolMRXZwprT9CQYz3CAvU2Y5zNnj.

## Compared to engine opponents
When no statistical uncertainty is specified, the estimate is derived from very few games (<100).

For variants marked with `*` a (usually much) stronger NNUE network exists, see [the variant NNUE list](https://fairy-stockfish.github.io/nnue/#current-best-nnue-networks), but the given test results always are for classical/handcrafted evaluation as a stable reference independent of NNUE improvements.

### 8x8 version
|  variant | relative elo | reference engine  |
|---|---|---|
| chess  | [-109.26 +-9.7](http://www.variantfishtest.org:6543/tests/view/603ba3cb6e23db669974e982) * | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | [-83.94 +-15.5](http://www.variantfishtest.org:6543/tests/view/603ba6316e23db669974e98a) * | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| giveaway  | [+76.06 +-14.2](http://www.variantfishtest.org:6543/tests/view/603ba6436e23db669974e98e)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| atomic| [-268.47 +-17.3](http://www.variantfishtest.org:6543/tests/view/603ba46a6e23db669974e988) * | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| 3check  | [+278.24 +-20.3](http://www.variantfishtest.org:6543/tests/view/603ba65a6e23db669974e994) * | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| king of the hill  | [-87.63 +-15.0](http://www.variantfishtest.org:6543/tests/view/603ba64c6e23db669974e990) * | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| racing kings  | [-32.05 +-12.1](http://www.variantfishtest.org:6543/tests/view/603ba6536e23db669974e992) * | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| horde  | [-132.54 +-16.3](http://www.variantfishtest.org:6543/tests/view/6016db326e23db669974e6fc) * | [MV-SF](https://github.com/ddugovic/Stockfish)  |
|   |   |   |
| losers  | [+53.58 +-21.0](http://www.variantfishtest.org:6543/tests/view/5f91af886e23db221d9e9337) * | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| extinction  | [+600.90 +-44.5](http://www.variantfishtest.org:6543/tests/view/603bbc776e23db669974e99a) * | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| placement  | [+748.80 +-68.8](http://www.variantfishtest.org:6543/tests/view/5daff2676e23db1ffe4a2651) * | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| seirawan  | [-109.83 +-19.4](http://www.variantfishtest.org:6543/tests/view/5f5d0de36e23db221d9e9177) * | [Seirawan-Stockfish](https://github.com/ianfab/Seirawan-Stockfish)  |
| shatranj  | [-0.69 +-12.4](http://www.variantfishtest.org:6543/tests/view/5f5d0d936e23db221d9e9175) * | [Shatranj-Stockfish](https://github.com/ianfab/Shatranj-Stockfish)  |
| makruk  | [+230.16 +-16.7](http://www.variantfishtest.org:6543/tests/view/5f5d0def6e23db221d9e9179) * | [Makruk-Stockfish](https://github.com/ianfab/Makruk-Stockfish)  |
|   |   |   |
| makruk  | +300 +-100 * | [Bilis v1.0](https://sites.google.com/site/deuteriumengine/files/makruk) |
| makruk  | +400 +-100 * | [NebiyuChess 1.45](https://sites.google.com/site/dshawul/home) |
| makruk  | >+400 * | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html) |
| shatranj  | >+400 * | [Tiyaga v1.0](https://sites.google.com/site/deuteriumengine/files/shatranj)  |
| shatranj  | >+400 * | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| shatranj  | >+400 * | [NebiyuChess 1.45](https://sites.google.com/site/dshawul/home)  |
| ASEAN  | >+400 * | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html) |
| sittuyin  | >+400 | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| shatar  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| losalamos  | +600 * | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html) |
| losalamos  | +700 * | [NebiyuAlien 1.45](https://sites.google.com/site/dshawul/home) |
|   |   |   |
| minishogi  | >+400 * | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| minishogi  | +400 * | [Crazywa](http://hgm.nubati.net/cgi-bin/gitweb.cgi?p=crazywa.git;a=summary)  |
| minishogi  | +250 * | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
| minishogi  | +250 * | [Lima v2-00](https://sites.google.com/site/deuteriumengine/files/shogi-5x5)  |
| minishogi  | +200 * | [Lima v4](https://sites.google.com/view/minishogi/engines/lima)  |
|   |   |   |
| breakthrough  | >+400 * | [GameMaster 2.0](https://dke.maastrichtuniversity.nl/m.winands/loa/download.html)  |

### Large-board version
For variants that are also supported by the normal version (i.e., variants on boards <= 8x8), using the version for large boards decreases playing strength by 50-200 Elo due to lower speed and a few functional differences. Playing strength estimates for variants with large boards are given below.

|  variant | relative elo | reference engine  |
|---|---|---|
| xiangqi  | +100 * | [Cyclone 0.55](http://www.xqbase.com/league/xqcyclone.htm)
| xiangqi  | +100 * | [Elephant Eye 3.31](https://github.com/xqbase/eleeye)
| xiangqi  | +300 * | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| xiangqi  | >+500 * | [MaxQi](http://home.hccnet.nl/h.g.muller/XQmaxqi.html)
| shogi  | -400 * | [apery wcsc26](https://github.com/HiraokaTakuya/apery/releases)
| shogi  | 0 * | [Gikou 2 D9](https://github.com/gikou-official/Gikou) |
| shogi  | +300 * | [apery (no eval file)](https://github.com/HiraokaTakuya/apery) |
| shogi  | +300 *  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
| shogi  | >+400 *  | [Crazywa](http://hgm.nubati.net/cgi-bin/gitweb.cgi?p=crazywa.git;a=summary)  |
| shogi  | >+400 *  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| capablanca  | +700 * | [NebiyuChess 1.45](https://sites.google.com/site/dshawul/home)  |
| capablanca  | +700 * | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
