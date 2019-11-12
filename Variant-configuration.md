User-defined variants can be added via an INI-style configuration file and be loaded at runtime without needing to recompile the program. See the [variants.ini](https://github.com/ianfab/Fairy-Stockfish/blob/master/src/variants.ini) in the repository as an example for such a variant configuration file.

## Loading variant configuration
You can either provide the configuration file at startup, e.g., "./stockfish load variants.ini", or you can load it at runtime by setting the "VariantPath" UCI option to the path of your configuration file.

## Variant configuration collection
This is a collection of variant configurations. **Feel free to add sections for variants you configured in order to share them with other users** (just click on edit at the top).

### Indian great chess
```
# Indian great chess
# https://www.chessvariants.com/historic.dir/indiangr1.html
[indiangreat]
pawn = p
knight = n
bishop = b
rook = r
queen = q
king = k
archbishop = v
chancellor = w
amazon = g
maxRank = 10
maxFile = 10
startFen = rnbqkgvbnr/ppppwwpppp/4pp4/10/10/10/10/4PP4/PPPPWWPPPP/RNBVGKQBNR w - - 0 1
promotionRank = 10
promotionPieceTypes = q
doubleStep = false
castling = false
```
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

pocketSize = 9

flagPiece = k
whiteFlag = d8 e8
blackFlag = d1 e1

# TODO: Restrict Queen drops to the throne room. Prevent pawn drops onto files with a pawn already present. 
``` 

### Xiangqihouse (Xiangqi + piece drops)
```
# Hybrid variant of xiangqi and crazyhouse
[xiangqihouse:xiangqi]
startFen = rheakaehr/9/1c5c1/p1p1p1p1p/9/9/P1P1P1P1P/1C5C1/9/RHEAKAEHR w - - 0 1
horse = h
elephant = e
variantTemplate = xiangqi
pieceDrops = true
capturesToHand = true
```