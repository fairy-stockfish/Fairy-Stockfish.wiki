To set up a lishogi bot with Fairy-Stockfish, it is recommended to use the lishogi bot client https://github.com/TheYoBots/Lishogi-Bot. Follow the instructions in its readme to set up your bot account and your bot client.

See https://lishogi.org/@/Fairy-Stockfish for an example of a bot set up with Fairy-Stockfish.

## Configuration
### NNUE
If you want to use NNUE networks to improve the strength of your Fairy-Stockfish bot, make sure to define the `EvalFile` option in the `usi_options` section according to https://github.com/ianfab/Fairy-Stockfish/wiki/Settings#evalfile. Please make sure that the NNUE file (commonly named `nn.bin`) is renamed to be starting with `shogi`, e.g., `shogi.nnue`, so that the engine knows it can use this network for shogi.

Some options for downloading strong shogi NNUE networks:
* Suisho4: https://t.co/xkY2oXKKJW?amp=1 -> `水匠4(210718).zip`
* Tanuki WCSC31: https://github.com/nodchip/tanuki-/releases/tag/tanuki-wcsc31-2021-05-04
* Suisho3: https://web.archive.org/web/20210127170100/https://www.uuunuuun.com/single-post/2019/05/28/installation-instruction-of-shogi-engines-v2019-may or https://github.com/gbtami/Fairy-Stockfish/releases/download/fishnet-090321/shogi.nnue