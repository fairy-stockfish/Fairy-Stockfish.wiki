This page gives an overview over games Fairy-Stockfish can practically solve (without claiming a game-theoretical proof).

- Dobutsu shogi: Gote wins
- Dobutsu shogi without promotion rule: Draw
- Micro shogi: Sente wins with 1.G34 (=b1b2), all other moves lose
- Kyoto shogi: Sente wins with 1.P14 (=e1e2+)
- Pawns-only chess: White wins with 1.b4/c4/f4/g4
- Gardner's minichess: Draw
- 3check-crazyhouse: White wins with 1.e3
- Othello 4x4: Second player wins
- Breakthrough 5x5: Second player wins

### Dobutsu shogi
```
setoption name multipv value 4
setoption name hash value 4096
setoption name UCI_Variant value dobutsu
position startpos
go depth 90
```

```
info depth 90 seldepth 87 multipv 1 score mate -43 nodes 2423491649 nps 889420 hashfull 338 tbhits 0 time 2724798 pv c1c2 a4a3 c2c1 b3b2 a1b2 c4b3 C@a1 C@a2 c1c2 a2a1+ b2a1 b3c2 b1c2 a3b3 c2b1 b4a3 E@b2 a3b4 b2c1 b3a3 a1b2 a3a4 b1c2 b4c4 b2c3 a4a3 c3b2 a3a2 C@a1 a2b2 c2b2 G@b3 b2b1 E@a3 G@c2 C@c3 c2b2 c4b4 b2a2 b4a4 a2a3 a4a3 a1a2 a3b4 b1a1 G@c2 a1b1 b4c4 E@a1 b3b4 a1b2 c4b3 a2a3 b4c4 b1a1 c2c1 b2c1 b3a3 G@a2 a3b3 a2b2 b3a4 b2a2 C@a3 c1b2 a3a2 a1a2 c3c2 C@b3 E@c3 b2c3 c4c3 b3b4+ a4b4 E@b2 c3b3 a2b1 b3b2 b1b2 E@a3 b2a1 E@b2 a1b1 G@a1 b1c2 C@c3
info depth 90 seldepth 87 multipv 2 score mate -43 nodes 2423491649 nps 889420 hashfull 338 tbhits 0 time 2724798 pv b1c2 b3b2 a1b2 c4b3 c2b1 a4a3 C@a1 C@a2 c1c2 a2a1+ b2a1 b3c2 b1c2 a3b3 c2b1 b4a3 E@b2 a3b4 b2c1 b3a3 a1b2 a3a4 b1c2 b4c4 b2c3 a4a3 c3b2 a3a2 C@a1 a2b2 c2b2 G@b3 b2b1 E@a3 G@c2 C@c3 c2b2 c4b4 b2a2 b4a4 a2a3 a4a3 a1a2 a3b4 b1a1 G@c2 a1b1 b4c4 E@a1 b3b4 a1b2 c4b3 a2a3 b4c4 b1a1 c2c1 b2c1 b3a3 G@a2 a3b3 a2b2 b3a4 b2a2 C@a3 c1b2 a3a2 a1a2 c3c2 C@b3 E@c3 b2c3 c4c3 b3b4+ a4b4 E@b2 c3b3 a2b1 b3b2 b1b2 E@a3 b2a1 E@b2 a1b1 G@a1 b1c2 C@c3
info depth 90 seldepth 87 multipv 3 score mate -43 nodes 2423491649 nps 889420 hashfull 338 tbhits 0 time 2724798 pv b1a2 a4a3 a2b1 b3b2 a1b2 c4b3 C@a1 C@a2 c1c2 a2a1+ b2a1 b3c2 b1c2 a3b3 c2b1 b4a3 E@b2 a3b4 b2c1 b3a3 a1b2 a3a4 b1c2 b4c4 b2c3 a4a3 c3b2 a3a2 C@a1 a2b2 c2b2 G@b3 b2b1 E@a3 G@c2 C@c3 c2b2 c4b4 b2a2 b4a4 a2a3 a4a3 a1a2 a3b4 b1a1 G@c2 a1b1 b4c4 E@a1 b3b4 a1b2 c4b3 a2a3 b4c4 b1a1 c2c1 b2c1 b3a3 G@a2 a3b3 a2b2 b3a4 b2a2 C@a3 c1b2 a3a2 a1a2 c3c2 C@b3 E@c3 b2c3 c4c3 b3b4+ a4b4 E@b2 c3b3 a2b1 b3b2 b1b2 E@a3 b2a1 E@b2 a1b1 G@a1 b1c2 C@c3
info depth 90 seldepth 85 multipv 4 score mate -42 nodes 2423491649 nps 889420 hashfull 338 tbhits 0 time 2724798 pv b2b3 c4b3 a1b2 a4a3 C@a1 C@a2 c1c2 a2a1+ b2a1 b3c2 b1c2 a3b3 c2b1 b4a3 E@b2 a3b4 b2c1 b3a3 a1b2 a3a4 b1c2 b4c4 b2c3 a4a3 c3b2 a3a2 C@a1 a2b2 c2b2 G@b3 b2b1 E@a3 G@c2 C@c3 c2b2 c4b4 b2a2 b4a4 a2a3 a4a3 a1a2 a3b4 b1a1 G@c2 a1b1 b4c4 E@a1 b3b4 a1b2 c4b3 a2a3 b4c4 b1a1 c2c1 b2c1 b3a3 G@a2 a3b3 a2b2 b3a4 b2a2 C@a3 c1b2 a3a2 a1a2 c3c2 C@b3 E@c3 b2c3 c4c3 b3b4+ a4b4 E@b2 c3b3 a2b1 b3b2 b1b2 E@a3 b2a1 E@b2 a1b1 G@a1 b1c2 C@c3
```

### Dobutsu shogi without promotion rule
https://github.com/fairy-stockfish/Fairy-Stockfish/tree/dobutsu_no_promotion
```
setoption name multipv value 4
setoption name hash value 4096
setoption name UCI_Variant value dobutsu
position startpos
go depth 90
```

```
info depth 90 seldepth 52 multipv 1 score cp 0 nodes 2745548262 nps 965315 hashfull 244 tbhits 0 time 2844199 pv b1a2 a4a3 a2b1 b3b2 a1b2 c4b3 C@a1 b4a4 c1c2 b3c2 b1c2 G@b3 b2c3 C@c4 c3b2 a4b4 E@a2 c4c3 c2c1 b3b2 c1b2 E@b3 b2b1 b3a4 G@b2 b4c4 b1c1 a4b3 a2b3 a3b3 b2b3 c4b3 G@b2 b3c4 E@b3 c4b4 c1b1 G@a3 b3a2 b4c4 b1c1 E@a4 c1b1 a4b3 b2b3 a3b3 a2b3 c4b3 G@b2 b3b4 E@b3
info depth 90 seldepth 52 multipv 2 score cp 0 nodes 2745548262 nps 965315 hashfull 244 tbhits 0 time 2844199 pv b1c2 b3b2 a1b2 c4b3 c2b1 a4a3 C@a1 b4a4 c1c2 b3c2 b1c2 G@b3 b2c3 C@c4 c3b2 a4b4 E@a2 c4c3 c2c1 b3b2 c1b2 E@b3 b2b1 b3a4 G@b2 b4c4 b1c1 a4b3 a2b3 a3b3 b2b3 c4b3 G@b2 b3c4 E@b3 c4b4 c1b1 G@a3 b3a2 b4c4 b1c1 E@a4 c1b1 a4b3 b2b3 a3b3 a2b3 c4b3 G@b2 b3b4 E@b3
info depth 90 seldepth 50 multipv 3 score cp 0 nodes 2745548262 nps 965315 hashfull 244 tbhits 0 time 2844199 pv b2b3 c4b3 a1b2 a4a3 C@a1 b4a4 c1c2 b3c2 b1c2 G@b3 b2c3 C@c4 c3b2 a4b4 E@a2 c4c3 c2c1 b3b2 c1b2 E@b3 b2b1 b3a4 G@b2 b4c4 b1c1 a4b3 a2b3 a3b3 b2b3 c4b3 G@b2 b3c4 E@b3 c4b4 c1b1 G@a3 b3a2 b4c4 b1c1 E@a4 c1b1 a4b3 b2b3 a3b3 a2b3 c4b3 G@b2 b3b4 E@b3
info depth 90 seldepth 59 multipv 4 score cp 0 nodes 2745548262 nps 965315 hashfull 244 tbhits 0 time 2844199 pv c1c2 a4a3 c2c1 b3b2 a1b2 c4b3 C@a1 b4a4 c1c2 b3c2 b1c2 G@b3 b2c3 C@c4 c3b2 a4b4 E@a2 c4c3 c2c1 b3b2 c1b2 E@b3 b2b1 b3a4 G@b2 b4c4 b1c1 a4b3 a2b3 a3b3 b2b3 c4b3 G@b2 b3c4 E@b3 c4b4 c1b1 G@a3 b3a2 b4c4 b1c1 E@a4 c1b1 a4b3 b2b3 a3b3 a2b3 c4b3 G@b2 b3a4 E@b3 a4b4 b1c1 G@a3 b3a2 b4c4 c1b1 E@b3
```

### Micro shogi
```
setoption name Threads value 36
setoption name hash value 65536
setoption name multipv value 50
setoption name UCI_Variant value micro
position startpos moves b1b2
go infinite
```

```
info depth 73 seldepth 85 multipv 1 score mate -42 nodes 245065325179 nps 13798604 hashfull 931 tbhits 0 time 17760153 pv d5d4 b2c2 c5c4 c1b2 d4c5 b2c3 c4c3- c2c3- c5b4 c3c2 B@b3 a1b2 b3c2+ d1c2 b5c4 c2d1 c4d5 B@d3 R@c4 d3b1 a5b5 b1a2 a4a3 a2b1 c4d4 b1c2 d5a2 R@d3 d4c4 d3d5 b4c5 c2d3 b5b4 d3c4+ a2c4+ d5c5+ B@b3 b2b3- c4b3- d1c1 b4c5 +B@c3 +R@c4 +L@d4 c5b5 c3b3- c4b3- +B@c2 +B@b1 c1d1 L@c4 R@c5 b5b4 c5c4+ b4c4 c2b3- c4b3 +L@c2 b3a2 c2b1- B@a4 B@c2 a4c2+ d1c2 R@c4 +R@c3 c4d4+ c3d4- L@c5 R@c4 +B@c3 c2c3 c5c4+ d4c4+ R@c1 B@c2 c1c2+ c3c2 B@d1 c2d1 a2b1 B@c2 b1a1 +B@b1
info depth 73 seldepth 85 multipv 2 score mate -42 nodes 245065325179 nps 13798604 hashfull 931 tbhits 0 time 17760153 pv c5b4 b2c2 d5d4 c1b2 d4c5 b2c3 b4c3- c2c3- c5b4 c3c2 B@b3 a1b2 b3c2+ d1c2 b5c4 c2d1 c4d5 B@d3 R@c4 d3b1 a5b5 b1a2 a4a3 a2b1 c4d4 b1c2 d5a2 R@d3 d4c4 d3d5 b4c5 c2d3 b5b4 d3c4+ a2c4+ d5c5+ B@b3 b2b3- c4b3- d1c1 b4c5 +B@c3 +R@c4 +L@d4 c5b5 c3b3- c4b3- +B@c2 +B@b1 c1d1 L@c4 R@c5 b5b4 c5c4+ b4c4 c2b3- c4b3 +L@c2 b3a2 c2b1- B@a4 B@c2 a4c2+ d1c2 R@c4 +R@c3 c4d4+ c3d4- L@c5 R@c4 +B@c3 c2c3 c5c4+ d4c4+ R@c1 B@c2 c1c2+ c3c2 B@d1 c2d1 a2b1 B@c2 b1a1 +B@b1
info depth 73 seldepth 77 multipv 3 score mate -38 nodes 245065325179 nps 13798604 hashfull 931 tbhits 0 time 17760153 pv c5c4 a1a2 d5d4 a2b3 c4c5 b2c2 b5c4 c1b2 c4b3+ c2b3- +L@b4 d2d3 b4b3- B@d2 a5b5 b2d4+ R@b1 L@c1 b1c1+ d2c1+ c5d4- d3d4+ L@c5 c1c2 c5c2+ d1c2 +B@c4 +R@d2 +B@b2 c2d1 b5b4 +L@d3 c4c5 R@c3 c5b5 d3c2 b4a3 c2b3- b5c4 c3c4+ b2b3- L@c2 b3a2 c4b5 a3b2 b5b4 a4a3 +B@c1 b2a1 d2c3 +L@b2 c1b2- a1b2 +L@c1 b2b1 b4b3 b1a1 b3a3- a1b1 a3b3 b1a1 c3b4 +B@b1 P@d2 a2b3+ b4b3- R@a2 B@c3 b1b2 b3b2+ a2b2+ +B@b1 a1b1 c3b2+ b1a1 +R@b1
info depth 72 seldepth 63 multipv 4 score mate -31 nodes 245065325179 nps 13798604 hashfull 931 tbhits 0 time 17760153 pv a5b4 a1a2 b5c4 a2b1 d5d4 b2c2 d4c3 c2c3- b4c3 b1c2 c3b4 L@b1 b4a5 c1b2 R@a3 b2a3+ a4a3+ b1b2 B@d4 c2b3 c4b3+ b2b3+ +L@a4 b3a4- a5a4 B@c2 +L@b3 c2b3+ a4b3 R@d3 b3a2 +L@b3 a2b1 b3c2 b1a1 d3d4+ c5d4- B@c3 +R@b2 c3b2+ a1b2 +L@c3 b2a1 R@c1 +B@b1 c1b1+ a3b1- c3d4- +B@b2 R@a3 R@a2 a3a2+ a1a2 R@a4 +R@a3 a4a3+ a2a3 B@c5 a3a4 +R@a3 a4a5 a3b4
info depth 72 seldepth 47 multipv 5 score mate -23 nodes 245065325179 nps 13798604 hashfull 931 tbhits 0 time 17760153 pv d5c4 b2c2 a5b4 a1a2 c5d4 c1b2 d4d5 d1c1 b4a5 c1b1 a5b4 a2b3 b4a5 b2a1 d5c5 a1c3 c4c3- c2c3- B@b4 c3c5+ b4c5+ L@b2 +R@c3 R@c2 c3c2- b3c2- R@d1 +R@c1 d1c1+ b1c1 a4a3 c2c5+ R@c3 B@c2 c3c5+ b2b5+ +L@b2 c1d1 a5b5 B@d3 c5c4 d3c4+ b5c4 +R@b3 c4d5 +R@c4
info depth 72 seldepth 47 multipv 6 score mate -23 nodes 245065325179 nps 13798604 hashfull 931 tbhits 0 time 17760153 pv c5d4 b2c2 d5c4 c1b2 d4d5 a1a2 d5c5 d1c1 a5b4 c1b1 b4a5 b2a1 c5d5 a2b3 d5c5 a1c3 c4c3- c2c3- B@b4 c3c5+ b4c5+ L@b2 +R@c3 R@c2 c3c2- b3c2- R@d1 +R@c1 d1c1+ b1c1 a4a3 c2c5+ R@c3 B@c2 c3c5+ b2b5+ +L@b2 c1d1 a5b5 B@d3 c5c4 d3c4+ b5c4 +R@b3 c4d5 +R@c4
info depth 72 seldepth 43 multipv 7 score mate -21 nodes 245065325179 nps 13798604 hashfull 931 tbhits 0 time 17760153 pv b5c4 b2c2 d5d4 c1b2 c4b5 a1a2 b5c4 b2d4+ c5d4- c2c3 +B@c5 L@b3 c4b3+ a2b3- L@b4 d2d3 d4c4 c3c4- c5c4- b3b4+ a5b4 R@b1 +R@b3 +L@c2 +L@b2 b1b2+ b3b2- B@c3 b4c5 c3b2+ R@a1 d1d2 a1a3 b2a3- a4a3+ +R@b4 c5b4 c2c3 b4b3 +L@b2 b3a2 R@a1
info depth 72 seldepth 21 multipv 8 score mate -10 nodes 245065325179 nps 13798604 hashfull 931 tbhits 0 time 17760153 pv a4a3 b2a3- b5a4 +P@b3 a5b4 a3a4+ b4a4 b3c5- R@b1 a1b2 b1c1+ d1c1 +B@b3 b2b3- a4b3 +B@b2 b3b4 B@c3 b4c5 +R@b4
info depth 72 seldepth 11 multipv 9 score mate -5 nodes 245065325179 nps 13798604 hashfull 931 tbhits 0 time 17760153 pv b5d3 d2d3+ a5b5 c1d2 b5c4 d3c5- c4c5 +B@b4 c5d4 +R@c3
```

### Kyoto shogi
```
setoption name Threads value 36
setoption name hash value 65536
setoption name multipv value 50
setoption name UCI_Variant value kyotoshogi
position startpos moves e1e2+
go infinite
```

```
info depth 57 seldepth 95 multipv 1 score mate -47 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv e5d4- b1c2+ d5c4+ a1b1- c4d3- b1b3+ a5a4+ b3a4- d3c4+ +P@e4 c5b4 e4d4- b4c3 d4d5+ c4d5- +L@b3 c3d4 d1e1- +P@a1 c1d2 b5c4- b3c4- d4c4 e1d3+ c4b4 +N@b3 b4c5 d2c3 a1a4- c3d2 +L@a3 d2d1 L@b5 b3c3- d5c4+ c2a4- a3a4- +P@e5 c5b4 c3b5+ c4b5- e5b5- +S@b3 S@c2 b3c2- e2c2- S@b2 +S@c3 b4a3 c3b2- a3b2 +S@c3 b2b1 +L@b2 b1a1 b2a3- +N@b2 a3a4+ S@b3 +L@c1 b3c2+ c1c2- a1a2 c3b2- a2b2 +S@d4 b2a2 +N@b2 a2a1 c2c4+ +S@e5 d4e5- a1b2 e5d4+ b2b1 +S@c2 b1a2
info depth 57 seldepth 79 multipv 2 score mate -39 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv e5e4- e2c2- d5d4+ b1b2+ e4e3+ b2d4- c5d4 a1a2- S@b4 +S@a1 d4c4 c1b1 a5a4+ a2a4+ b5a4- d1c1- L@a3 +P@d4 c4c5 d4b4- a3a1+ b1a1 S@b2 a1a2 b2c1+ c2c3+ +N@c4 c3c4- c5c4 +S@b3 c4d4 +L@c4 d4d3 +N@c2 d3e2 c2c1- +P@d2 a2a3 a4b2+ S@d1 d2d1- a3b2 e2e1 +N@d3 e3d3- c1d3+ N@e5 b3d1- e5d3+ +P@e4 +S@e3 e4e3- e1d1 +L@c1 d1e1 e3e4+ +S@e2 S@d1 +N@e3 d1e2+ e3e2- S@d1 +S@a4 d1e2+ d3e2- e4e2- S@d2 c1d2- a4b3- b2b3 e1d2 +S@c3 d2d1 +S@c2 d1e2 +N@d1 e2e3 c3d2-
info depth 57 seldepth 75 multipv 3 score mate -37 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv d5d4+ a1b2- d4b2- b1b2+ e5d5- d1c2- +L@d3 +S@b3 a5a4+ b3a4- b5a4- +P@a5 c5c4 a5a4- d3c2- e2c2- d5d2+ c1b1 c4d3 c2c3+ d3e2 +N@c1 d2c1- b2c1- +S@e4 b1a2 +N@d3 +L@e3 e2e3 +L@d2 e3d4 c3d3- e4d3- c1b2+ d4c5 a4a5+ L@b5 N@b3 c5d5 d2d3- d5e4 d3d4+ e4e3 a5b5- e3e2 +S@d3 e2e1 +L@e2 e1d1 a2a3 +P@d2 e2d2- d1d2 +P@e2 d2d1 b2c3- d1c1 c3d2+ c1d1 b3c5+ +L@a5 d2a5- +N@c3 +L@e1 d1c1 a5b4+ c3d3- b4d2- c1b1 d2d3+ +S@c2 d3c2- b1a1 +S@b2
info depth 56 seldepth 65 multipv 4 score mate -32 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv a5a4+ a1b2- e5e4- b2b5+ c5b5 N@c3 b5c5 c3d5+ c5d5 e2e4- +N@c3 L@d2 d5c4 d1c2- c3d2- e4e5+ L@b3 +S@d5 c4c3 d5b3- c3b3 +L@b2 b3c4 b2a2- +S@c3 a2a4+ c3e5- +P@e3 +L@d3 c2b4+ c4d4 e3d3- d4d3 b1c2+ d3e3 L@e1 +P@e2 e1e2+ e3e2 c2d1- e2d3 +P@b3 d3e4 d1c2+ e4d5 c1d2 +P@d4 b3d3- d4b4- +N@d4 e5d4+ d3d4+ d5c5 a4b4- +L@c3 d2c3 N@d5 c3b3 d5c3+ b3c3 +N@c4 d4c4- c5d5 S@d4
info depth 56 seldepth 25 multipv 5 score mate -12 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv c5c4 e2e5- a5a4+ a1a2- a4a2- b1a2+ c4c5 d1c2- +L@d3 +L@d2 d3c2- d2c2- d5c4+ c2c4+ b5c4- a2c4- c5c4 N@d2 c4b5 S@c4 b5a5 +L@b5 a5a4 +P@a5
info depth 56 seldepth 25 multipv 6 score mate -12 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv b5c4- a1a2- e5d4- a2a5+ c5b4 +P@a4 b4c3 a4c4- c3c4 d1c2- +P@a1 c1b2 c4d3 +N@e3 d3c4 b2a1 d4d2+ a1b2 d2c2- b1a2+ +N@b3 a2b3- c4c5 +P@b5
info depth 56 seldepth 23 multipv 7 score mate -11 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv d5c4+ e2e5- c4b3- a1b2- b3b2+ b1b2+ a5a4+ d1c2- +L@d3 +L@c3 d3c2- c1c2 +N@d4 c3d4- a4d4- b2d4- c5d4 +S@c3 d4e4 +P@d4 e4e5 +L@e4
info depth 56 seldepth 23 multipv 8 score mate -11 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv b5b4- e2e5- a5a4+ a1b2- c5c4 +L@b3 c4c5 b3a4- d5d4+ b2b4+ c5b4 d1c2- b4c5 +P@b5 c5c4 c2b4+ c4d3 +N@d2 d3e4 b1c2+ +L@d3 c2d3-
info depth 56 seldepth 21 multipv 9 score mate -10 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv d5e4+ b1b2+ a5a4+ b2e5- c5d5 d1d2- e4d3- a1b1- d3d2+ c1d2 b5c4- d2c3 +N@d3 c3d3 c4d2+ d3d2 d5c5 +L@b5 c5d5 +N@c5
info depth 56 seldepth 21 multipv 10 score mate -10 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv c5b4 a1b2- b4c5 e2e5- a5a4+ d1c2- d5e4+ b1a2+ e4c2- c1c2 +N@b3 a2b3- c5d4 +L@d3 d4c5 S@b4 b5b4- b3b4+ a4b4- +N@c4
info depth 56 seldepth 21 multipv 11 score mate -10 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv b5a4- e2e5- c5d4 c1d2 d4e5 d1c2- +P@c4 +L@d3 c4c2- b1c2+ +N@d4 +P@b5 d4d3- c2d3- +L@c5 b5c5- a4b2+ L@e1 d5e4+ e1e4+
info depth 56 seldepth 19 multipv 12 score mate -9 nodes 769453143010 nps 11937882 hashfull 1000 tbhits 0 time 64454742 pv c5d4 b1b2+ d4c4 b2e5- a5a4+ a1b1- b5b4- c1d2 c4c5 d2c3 d5c4+ e5d4+ c5b5 L@a3 c4e2- b1b4+ a4b4- +N@a4
```

### Pawns-only chess
https://github.com/fairy-stockfish/Fairy-Stockfish/tree/pawnsonly
```
setoption name hash value 2048
setoption name multipv value 16
setoption name UCI_Variant value pawnsonly
position startpos
go depth 40
```

```
info depth 40 seldepth 38 multipv 1 score mate 18 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv b2b4 g7g5 c2c4 f7f5 d2d4 g5g4 e2e3 g4g3 f2g3 e7e6 g3g4 f5g4 e3e4 d7d6 d4d5 e6d5 e4d5 h7h6 a2a4 g4g3 h2g3 h6h5 b4b5 b7b6 g3g4 h5h4 g4g5 h4h3 g2h3 a7a5 b5a6 c7c6 a6a7 c6d5 a7a8 
info depth 40 seldepth 36 multipv 2 score mate 18 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv g2g4 b7b5 f2f4 b5b4 e2e4 c7c5 d2d3 h7h6 a2a4 b4a3 b2a3 g7g6 h2h4 f7f6 f4f5 g6g5 h4h5 a7a6 c2c3 e7e5 f5e6 d7e6 d3d4 c5d4 c3d4 f6f5 e4f5 e6f5 g4f5 g5g4 f5f6 a6a5 f6f7 g4g3 f7f8 
info depth 40 seldepth 40 multipv 3 score mate 20 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv f2f4 c7c5 e2e4 h7h5 c2c4 d7d6 g2g3 g7g6 f4f5 a7a6 a2a3 b7b5 b2b3 g6f5 e4f5 e7e6 c4b5 a6b5 f5e6 f7e6 h2h3 d6d5 g3g4 c5c4 b3c4 h5g4 h3g4 b5b4 a3b4 d5c4 g4g5 c4c3 d2c3 e6e5 g5g6 e5e4 g6g7 e4e3 g7g8 
info depth 40 seldepth 40 multipv 4 score mate 20 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv c2c4 f7f5 d2d4 a7a5 f2f4 e7e6 b2b3 b7b6 c4c5 b6c5 d4c5 h7h6 h2h3 g7g5 g2g3 d7d6 c5d6 c7d6 f4g5 h6g5 a2a3 e6e5 b3b4 a5b4 a3b4 f5f4 g3f4 g5g4 h3g4 e5f4 b4b5 f4f3 e2f3 d6d5 b5b6 d5d4 b6b7 d4d3 b7b8 
info depth 40 seldepth 39 multipv 5 score mate -19 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv b2b3 c7c5 c2c4 g7g5 a2a3 f7f5 b3b4 d7d6 h2h3 f5f4 g2g4 f4g3 f2g3 h7h5 g3g4 h5g4 h3g4 e7e6 e2e4 c5b4 a3b4 e6e5 d2d3 a7a6 c4c5 d6c5 b4c5 a6a5 c5c6 b7c6 d3d4 e5d4 e4e5 d4d3 e5e6 d3d2 e6e7 d2d1 
info depth 40 seldepth 37 multipv 6 score mate -18 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv e2e3 b7b5 g2g4 e7e5 f2f4 e5f4 e3f4 c7c5 f4f5 d7d6 a2a3 d6d5 b2b3 h7h6 a3a4 b5b4 a4a5 a7a6 h2h3 g7g6 f5g6 f7g6 h3h4 c5c4 g4g5 h6h5 b3c4 d5c4 d2d3 c4d3 c2d3 b4b3 d3d4 b3b2 d4d5 b2b1 
info depth 40 seldepth 37 multipv 7 score mate -18 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv a2a4 g7g5 f2f3 c7c5 a4a5 d7d5 e2e4 d5d4 e4e5 h7h5 g2g3 g5g4 f3f4 e7e6 f4f5 e6f5 d2d3 b7b5 a5b6 a7b6 c2c4 d4c3 b2c3 b6b5 d3d4 c5d4 c3d4 b5b4 e5e6 f7e6 d4d5 b4b3 d5e6 b3b2 h2h3 b2b1 
info depth 40 seldepth 37 multipv 8 score mate -18 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv d2d3 g7g5 d3d4 b7b5 d4d5 a7a5 e2e3 h7h5 f2f4 g5f4 e3f4 h5h4 c2c3 a5a4 b2b3 a4b3 a2b3 e7e6 c3c4 b5b4 g2g4 h4g3 h2g3 f7f5 c4c5 e6d5 g3g4 f5g4 c5c6 d7c6 f4f5 g4g3 f5f6 g3g2 f6f7 g2g1 
info depth 40 seldepth 37 multipv 9 score mate -18 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv h2h4 b7b5 g2g4 c7c5 c2c3 e7e5 f2f3 d7d6 d2d3 d6d5 e2e3 c5c4 d3d4 e5d4 e3d4 f7f5 g4f5 h7h5 f3f4 a7a6 b2b4 c4b3 a2b3 a6a5 f5f6 g7f6 c3c4 d5c4 b3c4 b5c4 f4f5 c4c3 d4d5 c3c2 d5d6 c2c1 
info depth 40 seldepth 37 multipv 10 score mate -18 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv f2f3 g7g5 c2c4 f7f5 e2e3 e7e5 b2b4 f5f4 e3f4 e5f4 c4c5 d7d6 d2d4 d6c5 d4c5 c7c6 a2a3 a7a6 a3a4 h7h6 g2g4 f4g3 h2g3 h6h5 b4b5 h5h4 g3h4 g5h4 b5a6 b7a6 f3f4 h4h3 f4f5 h3h2 a4a5 h2h1 
info depth 40 seldepth 37 multipv 11 score mate -18 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv g2g3 g7g5 g3g4 c7c5 a2a4 d7d5 a4a5 e7e6 b2b3 e6e5 c2c3 e5e4 d2d3 e4d3 e2d3 d5d4 c3d4 c5d4 b3b4 a7a6 h2h3 f7f6 f2f3 h7h6 b4b5 a6b5 h3h4 g5h4 a5a6 b7a6 f3f4 h4h3 f4f5 h3h2 g4g5 h6g5
info depth 40 seldepth 39 multipv 12 score mate -18 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv h2h3 b7b5 h3h4 f7f5 a2a3 c7c5 b2b3 d7d5 c2c3 c5c4 b3c4 d5c4 h4h5 e7e5 d2d3 c4d3 e2d3 a7a5 g2g3 a5a4 f2f3 h7h6 g3g4 f5f4 g4g5 h6g5 h5h6 g7h6 d3d4 e5e4 f3e4 f4f3 d4d5 f3f2 e4e5 f2f1 
info depth 40 seldepth 37 multipv 13 score mate -18 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv d2d4 b7b5 h2h3 g7g5 e2e3 h7h5 e3e4 f7f6 d4d5 a7a5 c2c3 h5h4 b2b3 b5b4 c3c4 c7c6 d5c6 d7c6 c4c5 e7e6 g2g4 h4g3 f2g3 f6f5 e4f5 e6f5 h3h4 g5h4 g3h4 f5f4 h4h5 f4f3 h5h6 f3f2 a2a4 f2f1 
info depth 40 seldepth 35 multipv 14 score mate -17 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv e2e4 g7g5 d2d4 b7b5 f2f3 h7h5 c2c3 f7f6 b2b3 e7e6 d4d5 e6d5 e4d5 f6f5 g2g3 g5g4 f3f4 a7a5 a2a3 a5a4 d5d6 c7d6 b3a4 b5a4 c3c4 d6d5 c4c5 d5d4 c5c6 d7c6 h2h3 g4h3 g3g4 h5g4
info depth 40 seldepth 35 multipv 15 score mate -17 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv c2c3 b7b5 e2e4 g7g5 d2d4 a7a5 f2f3 c7c6 g2g3 d7d6 d4d5 c6d5 e4d5 e7e6 h2h4 g5h4 d5e6 f7e6 g3h4 h7h5 b2b3 b5b4 c3b4 a5b4 f3f4 d6d5 f4f5 e6f5 a2a3 b4a3 b3b4 a3a2 b4b5 a2a1 
info depth 40 seldepth 35 multipv 16 score mate -17 nodes 52290435219 nps 1359031 hashfull 1000 tbhits 0 time 38476253 pv a2a3 b7b5 e2e4 g7g5 d2d3 a7a5 d3d4 h7h5 f2f3 f7f6 e4e5 f6e5 d4e5 a5a4 g2g3 e7e6 h2h3 h5h4 g3h4 g5h4 b2b4 a4b3 c2b3 c7c5 a3a4 b5a4 b3a4 c5c4 a4a5 c4c3 a5a6 c3c2 f3f4 c2c1
```

### Gardner's minichess
```
setoption name hash value 1024
setoption name multipv value 7
setoption name UCI_Variant value gardner
position startpos
go depth 42
```
```
info depth 42 seldepth 35 multipv 1 score cp 0 nodes 8350042573 nps 691800 hashfull 1000 tbhits 0 time 12070022 pv d2d3 c4c3 b2c3 b4c3 d3e4 d5e4 a2a3 e4d5 d1d3 d5e4 e1d1 e5d5 d1e1
info depth 42 seldepth 16 multipv 2 score cp 0 nodes 8350042573 nps 691800 hashfull 1000 tbhits 0 time 12070022 pv e2e3 a4a3 c2c3 d4e3 d2e3 d5d3 d1d2 b4c3 b2c3 a5a4 d2d1 e5d5 c1d2 a4a5 d2c1
info depth 42 seldepth 21 multipv 3 score cp 0 nodes 8350042573 nps 691800 hashfull 1000 tbhits 0 time 12070022 pv a2a3 b4a3 b2a3 c4c3 e2e3 d4e3 d2e3 d5d1 e1d1 e5d5 a1a2 d5c4 d1e1 c4d5 e1e2 d5c4 e2d1 c4d5 d1e2
info depth 42 seldepth 51 multipv 4 score cp 0 nodes 8350042573 nps 691800 hashfull 1000 tbhits 0 time 12070022 pv c2c3 b4c3 d2c3 e4e3 c3d4 c5d4 d1c2 a4a3 b1c3 a3b2 c1b2 b5c3 b2c3 a5a3 c3d4 d5d4 a1d1 a3a2 c2a2 d4c3 d1d2 e3d2 a2d2 c3a1 d2d1 a1d1 e1d1 e5e4 d1d2 c4c3 d2c3 e4e3 c3c4 e3e2 c4b4 e2d3 b4a4 d3e2 a4b3 e2d2 b3b2 d2d3 b2a2 d3c2 a2a3 c2c3 a3a4 c3d2 a4b3 d2d3
info depth 42 seldepth 69 multipv 5 score mate -27 nodes 8350042573 nps 691800 hashfull 1000 tbhits 0 time 12070022 pv b2b3 a4b3 d2d3 b3c2 d1c2 c4d3 c2b2 d3e2 b1d2 a5a3 d2b1 a3d3 b2e2 b4b3 a2a3 b5a3 c1a3 d3e3 b1d2 e3e2 e1e2 c5a3 a1a3 d5b5 e2d1 b3b2 d1c2 e4e3 d2c4 b5c4 c2b2 c4b4 a3b3 b4b3 b2b3 e3e2 b3a4 e2e1q a4b3 e1c3 b3a4 c3b2 a4a5 d4d3 a5a4 d3d2 a4a5 b2c3 a5b5 d2d1r b5a4 d1a1 a4b5
info depth 42 seldepth 51 multipv 6 score mate -25 nodes 8350042573 nps 691800 hashfull 1000 tbhits 0 time 12070022 pv b1c3 b4c3 e2e3 c3b2 c1b2 c4c3 b2c1 d4e3 d2e3 d5d1 e1d1 b5a3 d1e2 a5b5 c1a3 c5a3 a1d1 b5d5 d1b1 d5d2 e2e1 e5d5 b1d1 d2d1 e1d1 d5c4 d1e2 a3c1 e2d1 c1e3 d1e1 c4b4 e1e2 e3d2 e2d1 b4a3 d1e2 a3a2 e2d1 a2a3 d1e2 a3b2 e2d1 a4a3 d1e2 a3a2 e2d1 a2a1q d1e2 a1e1
info depth 42 seldepth 51 multipv 7 score mate -25 nodes 8350042573 nps 691800 hashfull 1000 tbhits 0 time 12070022 pv b1a3 b4a3 e2e3 a3b2 c1b2 c4c3 b2c1 d4e3 d2e3 d5d1 e1d1 b5a3 d1e2 a5b5 c1a3 c5a3 a1d1 b5d5 d1b1 d5d2 e2e1 e5d5 b1d1 d2d1 e1d1 d5c4 d1e2 a3c1 e2d1 c1e3 d1e1 c4b4 e1e2 e3d2 e2d1 b4a3 d1e2 a3a2 e2d1 a2a3 d1e2 a3b2 e2d1 a4a3 d1e2 a3a2 e2d1 a2a1q d1e2 a1e1
```

### 3check-crazyhouse
```
load variants.ini
setoption name hash value 2048
setoption name multipv value 20
setoption name UCI_Variant value 3check-crazyhouse
position startpos moves e2e3
go depth 49
```
```
info depth 49 seldepth 37 multipv 1 score mate -18 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv e7e6 d1h5 d8e7 b1c3 a7a6 h5e5 b8c6 e5c7 g8f6 g1f3 e7d6 c7d6 f8d6 P@h6 Q@g4 h6g7 g4g7 P@e5 f6g4 c3e4 d6e7 f3d4 c6d8 Q@g3 g7h6 g3g4 h6e3 f1e2 e3e2 d4e2 e7b4 g4e6 f7e6 Q@g8 h8g8 N@d6
info depth 49 seldepth 33 multipv 2 score mate -16 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv b8c6 d1h5 g7g6 h5h4 g8h6 b1c3 f8g7 f1c4 e8f8 g1f3 h6f5 h4f4 c6b4 e1g1 b4c2 c4f7 P@f6 f7g6 h7g6 f3e5 B@f7 e5g6 f7g6 P@h6 h8h6 f4h6 N@h3 g2h3 f5h6 R@h8 g7h8 P@g7
info depth 49 seldepth 33 multipv 3 score mate -16 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv g8f6 g1f3 b8c6 f3g5 c6e5 g5f7 e5f7 P@e6 d7e6 f1b5 c8d7 b5d7 d8d7 d1f3 B@h4 B@g3 h4g3 h2g3 B@g1 h1g1 P@h2 g1h1 N@b4 B@a4 c7c6 f3f6 d7d2 b1d2 b4c2 a4c2 g7f6 N@d6
info depth 49 seldepth 31 multipv 4 score mate -15 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv g8h6 d1h5 e7e6 b1c3 d8f6 g1f3 f8e7 f1b5 e8g8 b5d3 g8h8 d3h7 b8c6 h7e4 c6b4 P@g5 f6c3 b2c3 b4c2 e4c2 P@h7 g5h6 N@d3 c2d3 h8g8 d3h7 g8h7 h6g7 h7g7 h5f7
info depth 49 seldepth 25 multipv 5 score mate -12 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv g7g6 d1f3 e7e6 b1c3 f8g7 f1b5 g8f6 c3e4 f6e4 f3e4 d8e7 N@d5 e8d8 d5e7 f7f6 Q@f7 N@f3 g2f3 c7c6 e7c6 b7c6 f7f6 g7f6 P@e7
info depth 49 seldepth 23 multipv 6 score mate -11 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv c7c6 d1h5 g8h6 b1c3 d8c7 f1c4 e8d8 g1f3 b8a6 f3g5 a6b4 e1g1 b4c2 h5h6 c7h2 h6h2 d7d6 h2d6 e7d6 Q@b6 a7b6 g5f7
info depth 49 seldepth 23 multipv 7 score mate -11 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv h7h5 d1f3 g8f6 f1c4 e7e6 b1c3 f8b4 c3e4 e8f8 e4f6 g7f6 N@g6 f8e8 g6h8 N@f8 h8f7 b4d2 c1d2 e8f7 c4e6 d7e6 f3f6
info depth 49 seldepth 21 multipv 8 score mate -10 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv a7a6 d1h5 g8h6 b1c3 g7g6 h5e5 f7f6 e5f4 g6g5 f1e2 h6f7 f4c4 d7d5 c4a4 c8d7 c3d5 d7a4 d5f6 e7f6 P@d7
info depth 49 seldepth 21 multipv 9 score mate -10 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv e7e5 f1c4 d8e7 d1h5 e8d8 g1f3 g8f6 h5e5 d7d6 e5e7 f8e7 f3g5 Q@d1 e1d1 c8g4 d1e1 h8e8 g5f7 d8d7 Q@d8
info depth 49 seldepth 19 multipv 10 score mate -9 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv b7b6 d1h5 g7g6 h5d5 e7e6 d5e6 f7e6 P@f7 e8f7 f1d3 f7f6 d3g6 Q@f1 e1f1 P@e2 g1e2 h7g6 P@e5
info depth 49 seldepth 19 multipv 11 score mate -9 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv a7a5 d1h5 g7g6 h5d5 e7e6 d5e6 f7e6 P@f7 e8f7 f1d3 f7g7 d3g6 Q@d1 e1d1 P@e2 g1e2 h7g6 P@f6
info depth 49 seldepth 17 multipv 12 score mate -8 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv b7b5 f1b5 e7e6 d1f3 g8f6 f3a8 f8e7 b5d7 b8d7 a8c6 e8g8 c6d7 B@h8 N@h6 g7h6 R@g7
info depth 49 seldepth 17 multipv 13 score mate -8 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv c7c5 d1h5 g7g6 h5c5 b8a6 f1a6 f8g7 N@c7 d8c7 c5c7 N@d3 c2d3 f7f6 c7c8 a8c8 P@f7
info depth 49 seldepth 17 multipv 14 score mate -8 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv g7g5 d1h5 e7e6 h5f7 e8f7 P@g6 h7g6 g1f3 f7e8 f3g5 P@f7 g5e4 Q@d1 e1d1 e6e5 e4f6
info depth 49 seldepth 17 multipv 15 score mate -8 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv h7h6 d1h5 g7g6 h5g6 f7g6 P@f7 e8f7 f1c4 f7g7 c4g8 Q@d1 e1d1 P@e2 g1e2 h8g8 N@f5
info depth 49 seldepth 17 multipv 16 score mate -8 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv b8a6 d1h5 g7g6 h5d5 e7e6 d5e6 f7e6 P@f7 e8f7 f1a6 Q@d1 e1d1 P@e2 g1e2 b7a6 N@e5
info depth 49 seldepth 11 multipv 17 score mate -5 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv d7d5 f1b5 c8d7 d1h5 g7g6 h5d5 d7b5 d5d8 e8d8 Q@e8
info depth 49 seldepth 11 multipv 18 score mate -5 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv d7d6 d1h5 g7g6 h5d5 e7e6 d5e6 f7e6 f1b5 c8d7 b5d7
info depth 49 seldepth 7 multipv 19 score mate -3 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv f7f5 d1h5 g7g6 h5g6 h7g6 P@f7
info depth 49 seldepth 7 multipv 20 score mate -3 nodes 14139664896 nps 791650 hashfull 1000 tbhits 0 time 17860986 pv f7f6 d1h5 g7g6 h5g6 h7g6 P@f7
```

### Othello 4x4
```
load variants.ini
setoption name multipv value 4
setoption name UCI_Variant value othello4
position startpos
go depth 245
```

```
info depth 245 seldepth 15 multipv 1 score mate -7 nodes 320765 nps 654622 tbhits 0 time 490 pv P@a3 P@a4 P@b4 P@a2 P@b1 P@c4 P@d4 P@d3 P@d2 P@a1 b1b1 P@c1 d2d2 a1a1
info depth 245 seldepth 15 multipv 2 score mate -7 nodes 320765 nps 654622 tbhits 0 time 490 pv P@b4 P@a4 P@a3 P@a2 P@b1 P@c4 P@d4 P@d3 P@d2 P@a1 b1b1 P@c1 d2d2 a1a1
info depth 245 seldepth 15 multipv 3 score mate -7 nodes 320765 nps 654622 tbhits 0 time 490 pv P@d2 P@d1 P@c1 P@b1 P@a2 P@d3 P@d4 P@c4 P@b4 P@a1 a2a2 P@a3 b4b4 a1a1
info depth 245 seldepth 15 multipv 4 score mate -7 nodes 320765 nps 654622 tbhits 0 time 490 pv P@c1 P@d1 P@d2 P@b1 P@a2 P@d3 P@d4 P@c4 P@b4 P@a1 a2a2 P@a3 b4b4 a1a1
```

### Breakthrough 5x5
Credits to @mtaktikos for the [initial analysis](https://github.com/fairy-stockfish/Fairy-Stockfish/discussions/242).
```
load variants.ini
setoption name hash value 1024
setoption name multipv value 50
setoption name UCI_Variant value breakthrough5
position startpos
go depth 40
```

```
info depth 40 seldepth 31 multipv 1 score mate -15 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv e2e3 d4e3 d2e3 d5d4 e3d4 e5d4 a2a3 b4a3 b2a3 b5b4 a3b4 a5b4 e1d2 e4d3 c2d3 c4d3 a1a2 c5c4 d2e3 d3e2 d1e2 d4e3 b1c2 b4c3 a2a3 c3b2 c1b2 e3d2 b2b3 d2c1
info depth 40 seldepth 31 multipv 2 score mate -15 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv d2d3 e4d3 e2d3 c4d3 c2d3 e5e4 d3e4 d5e4 a2a3 b4a3 b2a3 c5b4 e1d2 e4d3 a3b4 a5b4 a1a2 b5c4 d2e3 d3e2 d1e2 d4e3 b1c2 b4c3 a2a3 c3b2 c1b2 e3d2 b2b3 d2c1
info depth 40 seldepth 31 multipv 3 score mate -15 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv b2b3 c4b3 c2b3 a4b3 a2b3 a5a4 b3a4 b5a4 d2d3 e4d3 e2d3 e5e4 e1e2 e4d3 e2d3 c5c4 d1c2 c4d3 c2d3 a4a3 a1a2 b4c3 d3c4 d5c4 b1c2 d4e3 c2d3 e3e2 d3c4 e2d1
info depth 40 seldepth 29 multipv 4 score mate -14 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv a2a3 b4a3 b2a3 b5b4 a3b4 c5b4 d2d3 e4d3 a1b2 d3e2 d1e2 a4b3 c2b3 c4b3 e1d2 a5a4 e2d3 a4a3 d3e4 d5e4 b2a3 b4a3 d2c3 d4c3 c1b2 a3b2 b1a2 b3a2
info depth 40 seldepth 29 multipv 5 score mate -14 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv c2c3 b4c3 b2c3 a5b4 a1b2 a4a3 b2a3 b4a3 b1c2 d4c3 d2c3 b5b4 e1d2 b4c3 d2c3 e5d4 d1d2 d4d3 c2d3 e4d3 e2d3 c4d3 c3d4 c5d4 d2c3 d3c2 c3d4 c2b1
info depth 40 seldepth 27 multipv 6 score mate -13 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv b2a3 b4a3 e2e3 d4d3 c2d3 c4d3 c1c2 b5c4 d2c3 a5b4 b1b2 a3b2 a1b2 b4b3 c2b3 a4b3 c3d4 c5d4 e3d4 e5d4 a2b3 c4b3 d1c2 d3c2 e1d2 c2b1
info depth 40 seldepth 27 multipv 7 score mate -13 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv c2d3 e4d3 e2d3 c4d3 b2b3 a4b3 a2b3 a5a4 b3a4 b5a4 c1b2 d5c4 d2c3 d4c3 b2c3 e5d4 c3d4 c5d4 a1b2 c4b3 e1d2 d4e3 d2c3 e3d2 c3b4 d2c1
info depth 40 seldepth 27 multipv 8 score mate -13 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv a2b3 a4b3 c2b3 c4b3 e2e3 d4e3 d2e3 a5a4 c1c2 b3c2 d1c2 b5c4 c2b3 c4b3 e1e2 a4a3 e3d4 e5d4 b2a3 b4a3 e2d3 a3a2 b1a2 b3c2 d3e4 c2b1
info depth 40 seldepth 27 multipv 9 score mate -13 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv c2b3 a4b3 a2b3 c4b3 e2e3 d4e3 d2e3 a5a4 c1c2 b3c2 d1c2 b5c4 c2b3 c4b3 e1e2 a4a3 e3d4 e5d4 b2a3 b4a3 e2d3 a3a2 b1a2 b3c2 d3e4 c2b1
info depth 40 seldepth 25 multipv 10 score mate -12 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv d2e3 d4e3 b2b3 a4b3 a2b3 e5d4 a1b2 a5a4 b1a2 c4b3 c2b3 d5c4 b3a4 b5a4 b2a3 b4a3 d1c2 c4c3 e1d2 e3d2 c1d2 c3d2 a2b3 d2c1
info depth 40 seldepth 25 multipv 11 score mate -12 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv e2d3 e4d3 c2d3 c4d3 b1c2 c5c4 c2d3 c4d3 b2b3 d5c4 b3c4 b5c4 c1c2 d3c2 d1c2 b4b3 a2b3 a4b3 c2b3 c4b3 d2d3 b3a2 e1e2 a2b1
info depth 40 seldepth 25 multipv 12 score mate -12 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv d2c3 d4c3 e2e3 d5d4 b2c3 b4c3 e3d4 e5d4 a2a3 c4b3 e1d2 c3d2 c1d2 b3c2 b1c2 e4e3 a3b4 a5b4 d2e3 d4e3 c2c3 e3d2 c3b4 d2c1
info depth 40 seldepth 25 multipv 13 score mate -12 nodes 573510947 nps 1440146 hashfull 869 tbhits 0 time 398231 pv b2c3 d4c3 d2c3 b4c3 a2a3 b5b4 a3b4 a5b4 e2e3 e5d4 c2b3 a4b3 e1d2 c3d2 c1d2 b4c3 d2c3 d4c3 e3d4 c5d4 d1c2 c3d2 c2b3 d2c1
```