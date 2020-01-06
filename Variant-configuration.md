User-defined variants can be added via an INI-style configuration file and be loaded at runtime without needing to recompile the program. See the [variants.ini](https://github.com/ianfab/Fairy-Stockfish/blob/master/src/variants.ini) in the repository as an example for such a variant configuration file.

## Loading variant configuration
You can either provide the configuration file at startup, e.g., "./stockfish load variants.ini", or you can load it at runtime by setting the "VariantPath" UCI option to the path of your configuration file.

## Variant configuration collection
This is a collection of variant configurations that can be copied into a variants.ini. **Feel free to add sections for variants you configured in order to share them with other users** (just click on edit at the top).

### Grand-house chess
```
# Hybrid variant of Grand-chess and crazyhouse, using Grand-chess as a template
[grandhouse:grand]
startFen = r8r/1nbqkcabn1/pppppppppp/10/10/10/10/PPPPPPPPPP/1NBQKCABN1/R8R[] w - - 0 1
pieceDrops = true
capturesToHand = true
```

### Shogun chess
Incomplete implementation of the rules from https://www.reddit.com/r/chessvariants/comments/dexlao/shogun_chess_a_new_variant/.
```
[shogun:crazyhouse]

archbishop = a
chancellor = c
commoner = g

promotionRank = 7
promotionLimit = q:1 a:1 c:1
promotionPieceTypes = g
promotedPieceType = r:c b:a n:a

pocketSize = 5

flagPiece = k
whiteFlag = d8 e8
blackFlag = d1 e1

# TODO: Restrict Queen drops to the throne room. Prevent pawn drops onto files with a pawn already present. 
``` 

### Checkmateless chess
https://lichess.org/forum/team-variant-testers/checkmateless-chess
```
[checkmateless:chess]
checking = false
stalemateValue = loss
```

### Sixth-rank chess
https://lichess.org/forum/team-variant-testers/sixth-rank-chess
```
[sixthrank:chess]
flagPiece = p
whiteFlag = *6
blackFlag = *3
```

### Fullmoon chess
https://lichess.org/forum/team-variant-testers/fullmoon-chess-variant
```
[fullmoon:chess]
pieceToCharTable = PNBRQ..AC............Kpnbrq..ac............k
archbishop = a
chancellor = c
startFen = rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR[CAca] w - - 0 1
promotionPieceTypes = qcarbn
pieceDrops = true
whiteDropRegion = *1
blackDropRegion = *8
castling = false
doubleStep = false
stalemateValue = loss
```

### Weak!
https://www.chessvariants.com/unequal.dir/weak.html
```
[weak:chess]
startFen = nnnnknnn/pppppppp/2p2p2/1pppppp1/8/8/PPPPPPPP/RNBQKBNR w KQ - 0 1
```