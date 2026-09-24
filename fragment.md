[fragmentchess:chess]
# now we add the archbishop and assign it "a" as an abbreviation
chancellor = r
# since bishops are obsolete now, we remove them. This isn't strictly required, but recommended.
rook = -
# we also need to update the promotion rules accordingly
promotionPieceTypes = q
# and now let's define the new starting position
maxRank = 5
maxFile = 5
startFen = rbkqn/ppppp/5/PPPPP/NQKBR w - 0 1