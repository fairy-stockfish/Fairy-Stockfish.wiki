While the linked [variants.ini](https://github.com/fairy-stockfish/Fairy-Stockfish/blob/master/src/variants.ini) file is useful, it does not properly explain some things. There are still outstanding questions about how things work. These are listed on this page as questions. Hopefully, they will be answered someday.
# [Bitboard]
An asterisk can also be used as a wildcard for ranks. So `a*` is the a-file.
# `chess960`
What exactly does "allow chess960 castling" mean? Does it work on boards with more or less than 8 files?
# `twoBoards`
This option allows for the engine to receive an external command that adds pieces to a player's hand. What is the syntax of this command?
# `startFen`
See https://www.chess.com/terms/fen-chess for an in-depth explanation. This will cover some of the differences made to accommodate variants.
## the board
### walls and ducks
An asterisk can be used in place of a piece letter to represent a wall. A wall is a piece that is owned by neither side that can't move or capture. It is also immune to being captured. However, there is an exception to this. If `wallingRule` is set to `duck`, walls act like the duck from Duck Chess. That means that after each move, the player who made said move must move a wall to an empty space. What happens if there is more than 1 wall already? Can you choose which wall to move? Can you move all of them?

The wall is defined already by Fairy-Stockfish's code and does not need to be defined in the variant configuration.
### piece letters
Piece letters other than "k", "q", "r", "b", "n", and "p" are of course used for the corresponding pieces. For example, if you have a line of the form `customPiece2 = w:CN`, you would use the letter "w" (or "W") like any other piece letter.
### pieces in hand
If there are pieces in hand, such as in a variant with drops, there needs to be a pair of brackets affixed to the end of the string representing the board state. Any pieces that start in hand should be put there. They should just be listed out. For example, in a crazyhouse variant in which each player starts with 2 pawns and a knight in hand, we would have `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR[PPNppn]` as the string representing the board state. Also, if no pieces start in hand, there should still be a pair of brackets, but nothing would be between the brackets.

Pieces that can enter through gating are also considered to be in hand. So the starting position of S-Chess is represented by a string containing `[EHeh]` for pieces in hand.
## castling rights
The castling rights section also contains the letters corresponding to the files on which gating is still allowed. So if white can gate on the b1 and h1 but can't castle, and black can still castle queenside but can't gate, we would have `BHq` representing that.
# `mobilityRegion`
This option controls where pieces can move to, not where they can move from. Pieces can move from outside their mobility region to inside it. When custom pieces are used, something like `mobilityRegionCustomPiece2` would be used. Remember to capitalize the "C" in "Custom" here!

Pieces can't be dropped to squares outside their mobility region.
# pawnTypes
Does this interact with `tripleStepRegionWhite` and `tripleStepRegionBlack`?