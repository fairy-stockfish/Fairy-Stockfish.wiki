By default Fairy-Stockfish uses a handcrafted evaluation function in order to evaluate chess variant positions. In order to improve playing strength compared to the classical/handcrafted evaluation, variant-specific NNUE (efficiently updatable neural network) evaluation files can be used. An overview of available NNUE evaluation files for variants can be found in the [list of networks in this wiki](https://github.com/ianfab/Fairy-Stockfish/wiki/List-of-networks).

### What is NNUE?
NNUE are efficiently updateable neural networks, which were first applied to shogi, then later also applied to official Stockfish. From there it made its way into Fairy-Stockfish. Several generalizations have been applied to the architecture of the neural network so that it can be used for different board sizes, arbitrary piece types, variants without kings, as well as variants with piece drops. See the [wiki of the training code](https://github.com/ianfab/variant-nnue-pytorch/wiki/Technical-details#variant-nnue-halfkav2-architecture) for technical details on these generalizations.

An overview over NNUE in general (not specific to variants or Fairy-Stockfish) can be found in the [chessprogramming wiki](https://www.chessprogramming.org/Stockfish_NNUE) as well as in the [documentation of the training code](https://github.com/ianfab/variant-nnue-pytorch/blob/master/docs/nnue.md).

### How is it trained?
For official Stockfish NNUE networks are trained using https://github.com/glinscott/nnue-pytorch. Variant NNUE evaluation files for Fairy-Stockfish are trained using a fork of that code which contains many generalizations for variants with respect to board size, piece types, etc.
* Variant NNUE training code: https://github.com/ianfab/variant-nnue-pytorch
* Fairy-Stockfish based training data generation: https://github.com/ianfab/Fairy-Stockfish/tree/tools

Documentation about the data generation and training process is available at https://github.com/ianfab/variant-nnue-pytorch/wiki. Trained networks can be uploaded using a [google form](https://forms.gle/8Am9LTqXQJo43ps79) and are then available for download [here](https://drive.google.com/drive/folders/1m5PpiI3Kjzk_ow7F5RkwKnbO0Td-qb9J?usp=sharing). The [list of networks](https://github.com/ianfab/Fairy-Stockfish/wiki/List-of-networks) should be updated accordingly after a new strongest network has been uploaded.

### How to use it?
In order to use NNUE evaluation for chess variants in Fairy-Stockfish, follow the below steps:
* Download the NNUE evaluation file you want to use from [patreon](https://www.patreon.com/ianfab) or [google drive](https://drive.google.com/drive/folders/1m5PpiI3Kjzk_ow7F5RkwKnbO0Td-qb9J?usp=sharing). You can look up the current best networks in the [list of networks](https://github.com/ianfab/Fairy-Stockfish/wiki/List-of-networks).
* Download a compatible Fairy-Stockfish release.
  * For HalfKA networks (v2.x) use the [latest release](https://github.com/ianfab/Fairy-Stockfish/releases), at least Fairy-Stockfish 14.
    * For Half(K)A networks after the architecture generalization (>=v2.5) at least Fairy-Stockfish 14.0.1 is required. This mainly applies to variants without one royal king per side (e.g., antichess, horde) or restrictions to the king (Xiangqi/Janggi).
  * For HalfKP networks (v1.x) or `nn.bin` NNUE networks from the shogi community (such as Suisho) use [Fairy-Stockfish 13.1](https://github.com/ianfab/Fairy-Stockfish/releases/tag/fairy_sf_13_1).
* Set the path of the downloaded NNUE file in the [`EvalFile` parameter](https://github.com/ianfab/Fairy-Stockfish/wiki/Settings#evalfile), either in your GUI or via the command line. Make sure that the name of the NNUE file starts with the name of the variant, as the file name is used to detect whether an NNUE file should be used for a given variant.
* When you select a variant for which an NNUE file was defined in the `EvalFile`, it will start using NNUE automatically. If the GUI you are using supports to print engine debug output (such as cutechess), you can check there whether Fairy-Stockfish prints a message starting like `NNUE evaluation using ... enabled` to make sure that it correctly detected it. 