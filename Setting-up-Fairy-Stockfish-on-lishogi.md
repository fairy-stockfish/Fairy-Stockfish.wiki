To set up a lishogi bot with Fairy-Stockfish, it is recommended to use the lishogi bot client https://github.com/TheYoBots/Lishogi-Bot. Follow the instructions in its readme to set up your bot account and your bot client.

See https://lishogi.org/@/Fairy-Stockfish for an example of a bot set up with Fairy-Stockfish.

## Configuration
### NNUE
If you want to use NNUE networks to improve the strength of your Fairy-Stockfish bot, make sure to define the `EvalFile` option in the `usi_options` section according to https://github.com/ianfab/Fairy-Stockfish/wiki/Settings#evalfile. Please make sure that the NNUE file name starts with `shogi`, so that the engine knows it can use this network for shogi.