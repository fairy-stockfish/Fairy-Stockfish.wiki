User-defined variants can be added via an INI-style configuration file and be loaded at runtime without needing to recompile the program. See the [variants.ini](https://github.com/ianfab/Fairy-Stockfish/blob/master/src/variants.ini) in the repository for documentation and examples of variant configuration.

## Loading variant configuration
You can either provide the configuration file at startup, e.g., `./stockfish load variants.ini`, or you can load it at runtime by setting the `VariantPath` UCI option to the path of your configuration file. In order to validate your variants.ini, run `./stockfish check variants.ini` on the command line, which should point you to potentially problematic parts of your configuration.

## Variant configuration collection
This is a collection of variant configurations that can be copied into a variants.ini. **Feel free to add sections for variants you configured in order to share them with other users** (just click on edit at the top).

### Grand-house chess
```ini
# Hybrid variant of Grand-chess and crazyhouse, using Grand-chess as a template
[grandhouse:grand]
startFen = r8r/1nbqkcabn1/pppppppppp/10/10/10/10/PPPPPPPPPP/1NBQKCABN1/R8R[] w - - 0 1
pieceDrops = true
capturesToHand = true
```

### Checkmateless chess
https://lichess.org/forum/team-variant-testers/checkmateless-chess
```ini
[checkmateless:chess]
checking = false
stalemateValue = loss
```

### Sixth-rank chess
https://lichess.org/forum/team-variant-testers/sixth-rank-chess
```ini
[sixthrank:chess]
flagPiece = p
whiteFlag = *6
blackFlag = *3
```

### Fullmoon chess
https://lichess.org/forum/team-variant-testers/fullmoon-chess-variant
```ini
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
```ini
[weak:chess]
startFen = nnnnknnn/pppppppp/2p2p2/1pppppp1/8/8/PPPPPPPP/RNBQKBNR w KQ - 0 1
```

### Orda chess
```ini
# Asymmetric variant with one army using pieces that move like knights but attack like other pieces (kniroo and knibis)
[orda:chess]
pieceToCharTable = PNBRQ...H............Kp...q..ah.y.........lk
centaur = h
knibis = a
kniroo = l
silver = y
promotionPieceTypes = qh
startFen = lhaykahl/8/pppppppp/8/8/8/PPPPPPPP/RNBQKBNR w KQ - 0 1
flagPiece = k
whiteFlag = *8
blackFlag = *1
```


### Gemini
```ini
# This variant is similar to Capablanca Chess, but with two archbishops and no chancellor piece.
[gemini:janus]
startFen = rnbaqkabnr/pppppppppp/10/10/10/10/PPPPPPPPPP/RNBAQKABNR w KQkq - 0 1
archbishop = a
pieceToCharTable = PNBRQ............A...Kpnbrq............a...k
castlingKingsideFile = i  
castlingQueensideFile = c
```

### Crowded Xiangqi
https://yawnoc.github.io/crowded-xiangqi
```ini
# Chinese Chess on half the board (5 × 9 intersections)
# Pawns (soldiers) are set to display as archbishops (via pieceToCharTable)
# so that WinBoard/XBoard won't disappear them on the last rank.
# https://github.com/ianfab/Fairy-Stockfish/issues/180#issuecomment-692910150
[crowdedxiangqi:xiangqi]
pieceToCharTable = .N.R.ABP.K.C...........n.r.abp.k.c..........
maxRank = 5
startFen = rnbakabnr/pcp1p1pcp/9/PCP1P1PCP/RNBAKABNR w - - 0 1
mobilityRegionBlackKing = d3 e3 f3 d4 e4 f4 d5 e5 f5
mobilityRegionBlackFers = d3 e3 f3 d4 e4 f4 d5 e5 f5
mobilityRegionBlackElephant = *1 *2 *3 *4 *5
soldierPromotionRank = 4
```