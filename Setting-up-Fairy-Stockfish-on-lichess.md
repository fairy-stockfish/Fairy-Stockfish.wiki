To set up a lichess bot with Fairy-Stockfish, it is recommended to use the lichess bot client https://github.com/ShailChoksi/lichess-bot. Follow the instructions in its readme to set up your bot account and your bot client. Also check the initial blog post introducing lichess bots https://lichess.org/blog/WvDNticAAMu_mHKP/welcome-lichess-bots.

See https://lichess.org/@/Fairy-Stockfish for an example of a bot set up with Fairy-Stockfish.

## Configuration
### Variants
Fairy-Stockfish supports all lichess variants, so make sure to enable/uncomment all variants in the config.yml.
### NNUE
If you want to use NNUE networks to improve the strength of your Fairy-Stockfish bot, make sure to define the `EvalFile` option in the `uci_options` section according to https://github.com/ianfab/Fairy-Stockfish/wiki/Settings#evalfile. See https://www.patreon.com/ianfab and the overview https://docs.google.com/spreadsheets/d/1fgGvBKleUOI1wZZbiNhpT98qhQ7mYuQ5kar1lTQ9g3w/edit?usp=sharing for the available NNUE networks.