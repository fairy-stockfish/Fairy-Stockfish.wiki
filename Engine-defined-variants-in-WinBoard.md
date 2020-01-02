#### Setup reported to be working for custom variants by @LittleMagician
1. Download [WinBoard latest vr](http://www.open-aurec.com/wbforum/viewtopic.php?t=51528)
2. Install Winboard but uncheck all boxes except xiangqi so that unnecessary engines aren't installed.
3. Download the engine [stockfish-windows-amd64.exe](https://github.com/gbtami/Fairy-Stockfish/releases) and also download variants.ini
4. Move your downloaded engine and variants.ini to the folder containing winboard.exe located at This PC C:\WinBoard-4.8.0\WinBoard
5. Open variants.ini and add the variants you wish from https://github.com/ianfab/Fairy-Stockfish/wiki/Variant-configuration by copying and pasting the code into the variants.ini notepad.
6. Now Open Winboard.exe and click ok at start up.
7. Under Engine go to Edit Engine List then copy and paste this line: "engine name" -fcp "stockfish-windows-amd64.exe"
8. For working variants paste the following line: "variant name" -fcp "stockfish-windows-amd64.exe load variants.ini" /variant=indiangreat
* Indian Great is the only variant that currently works with the line you copied from step 8 and for indian great to work * legality must be unchecked at all times.
* Because Legality isn't ckecked you're able to make illegal moves but if you do the engine will stop working and won't reply to your move. If you make an illegal move accidentally you'll have to restart the game by clicking New Game.
9. To play a different custom variant on Edit Engine List just copy and paste the following line: "Myvariants" -fcp "stockfish-windows-amd64.exe load variants.ini"
10. Next under Engine load MYvariants.
11. Go to Options then General and uncheck Test Legality.
12. To access the variants from your variants.ini file go to Engine #1 Settings and on the drop down of UCI_Variant select the variant you wish to play.
13. Once loaded you must enable Test Legality again since it was unchecked so that the variant could be loaded correctly.