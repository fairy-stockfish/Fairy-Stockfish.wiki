## General
Due to the less specialized (more generic) search, evaluation, and move generation code, this fork usually has a lower performance compared to Stockfish forks specialized for certain (sets of) variants. The Elo differences are in the range of 0 to 500 Elo. However, it outperforms most chess variant engines that are not derived from Stockfish.

### Chess
For standard chess, functionality is almost identical with official or multi-variant Stockfish, but the the slowdown (2-3x) due to overhead for fairy pieces and variants leads to 150-200 Elo weaker performance.

### Popular/lichess variants
For variants that are also supported by multi-variant Stockfish (Crazyhouse, antichess, 3check, etc.), playing strength usually is 300-600 Elo below multi-variant Stockfish, but mostly above all other variant engines.

### Fairy chess variants
The playing strength for fairy chess variants (shatranj, makruk, minishogi, etc.) seems to be above most other engines (e.g., Sjaak, FairyMax) and on par with the best engines in the respective variant (except for Shogi), e.g., Shokidoki (minishogi).

## Measurements
When no statistical uncertainty is specified, the estimate is derived from very few games (<100).

### Normal version
|  variant | relative elo | reference engine  |
|---|---|---|
| chess  | [-149.89 +-10.9](http://35.161.250.236:6543/tests/view/5b6b65246e23db0fbab0dc58)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | [-518.96 +-51.3](http://35.161.250.236:6543/tests/view/5beb5cd46e23db7639060c8a)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| giveaway  | [-481.10 +-45.0](http://35.161.250.236:6543/tests/view/5bebe7046e23db7639060c8e)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| losers  | [-368.59 +-34.6](http://35.161.250.236:6543/tests/view/5bab55676e23db0fbab0ddda)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| 3check  | [-377.87 +-35.6](http://35.161.250.236:6543/tests/view/5b917ea86e23db0fbab0dd54)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| king of the hill  | [-360.55 +-32.4](http://35.161.250.236:6543/tests/view/5b919f986e23db0fbab0dd58)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| racing kings  | [-417.32 +-33.5](http://35.161.250.236:6543/tests/view/5bad0c766e23db0fbab0dde4)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| extinction  | [-392.58 +-36.7](http://35.161.250.236:6543/tests/view/5bab55706e23db0fbab0dddc)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
|   |   |   |
| placement  | >+400 | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| shatranj  | [-371.33 +-24.7](http://35.161.250.236:6543/tests/view/5bad0d5d6e23db0fbab0dde7) | [Shatranj-Stockfish](https://github.com/ianfab/Shatranj-Stockfish)  |
| makruk  | -200  | [Makruk-Stockfish](https://github.com/ianfab/Makruk-Stockfish)  |
| ASEAN  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| sittuyin  | >+400 | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| shatar  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| losalamos  | +300  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| minishogi  | +300   | [Crazywa](http://hgm.nubati.net/cgi-bin/gitweb.cgi?p=crazywa.git;a=summary)  |
| minishogi  | +200  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
| euroshogi  | +400  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |

### Large board version
|  variant | relative elo | reference engine  |
|---|---|---|
| shogi  | <-400  | [Bonanza](http://hgm.nubati.net/bonanza.html) ([for Linux](https://github.com/ianfab/bonanza))  |
| shogi  | 0  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
| shogi  | +200  | [Crazywa](http://hgm.nubati.net/cgi-bin/gitweb.cgi?p=crazywa.git;a=summary)  |
| shogi  | +200  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| capablanca  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |
| courier  | >+400  | [Sjaak II](http://www.eglebbk.dds.nl/program/chess-index.html)  |