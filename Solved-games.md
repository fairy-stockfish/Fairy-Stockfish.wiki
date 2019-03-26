This page gives an overview over games Fairy-Stockfish can practically solve (without claiming a game-theoretical proof).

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
https://github.com/ianfab/Fairy-Stockfish/tree/dobutsu_no_promotion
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

### Pawns-only chess
https://github.com/ianfab/Fairy-Stockfish/tree/pawnsonly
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
https://github.com/ianfab/Fairy-Stockfish/tree/gardner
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