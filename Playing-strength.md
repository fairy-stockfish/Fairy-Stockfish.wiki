### Chess
For standard chess, functionality is almost identical with official or multi-variant Stockfish, but the the slowdown (2-3x) due to overhead for fairy pieces and variants leads to 150-200 Elo weaker performance.

### Popular/lichess variants
For variants that are also supported by multi-variant Stockfish (Crazyhouse, antichess, 3check, etc.), playing strength usually is 300-600 Elo below multi-variant Stockfish, but mostly above all other variant engines.

### Fairy chess variants
The playing strength for fairy chess variants (shatranj, makruk, minishogi, etc.) seems to be above most other engines (e.g., Sjaak, FairyMax) and on par with the best engines in the respective variant, e.g., Shokidoki (minishogi).

## Measurements
When no statistical uncertainty is specified, the estimate is derived from very few games (<100).

|  variant | relative elo | reference engine  |
|---|---|---|
| chess  | [-149.89 +-10.9](http://35.161.250.236:6543/tests/view/5b6b65246e23db0fbab0dc58)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| crazyhouse  | [-663.25 +-77.2](http://35.161.250.236:6543/tests/view/5b917e5d6e23db0fbab0dd4e)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| giveaway  | [-680.57 +-81.4](http://35.161.250.236:6543/tests/view/5b917e9e6e23db0fbab0dd52)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| losers  | [-485.85 +-46.8](http://35.161.250.236:6543/tests/view/5b919fa66e23db0fbab0dd5a)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
| 3check  | [-377.87 +-35.6](http://35.161.250.236:6543/tests/view/5b917ea86e23db0fbab0dd54)  | [MV-SF](https://github.com/ddugovic/Stockfish)  |
|   |   |   |
| shatranj  | -300 | [Shatranj-Stockfish](https://github.com/ianfab/Shatranj-Stockfish)  |
| makruk  | -200  | [Makruk-Stockfish](https://github.com/ianfab/Makruk-Stockfish)  |
| minishogi  | 0  | [Shokidoki ICGA15](http://home.hccnet.nl/h.g.muller/shokidoki.html)  |
| minishogi  | +200   | [Crazywa](http://hgm.nubati.net/cgi-bin/gitweb.cgi?p=crazywa.git;a=summary)  |