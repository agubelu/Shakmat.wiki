Moves are always encoded as "from square - to square", for example, `g1h3` means that the piece in `g1` is moved to `h3`. Captures are always implicit and never explicitly stated, including [en passant](https://en.wikipedia.org/wiki/En_passant) pawn captures. However, there are two exceptions to this format:
- **Pawn promotions** include the piece type that the pawn is promoting to, for example, `b7b8q` means that the pawn on `b7` is advancing to `b8` and promoting to a queen. Possible promotion values are `q` for queen, `r` for rook, `n` for knight and `b` for bishop.
- **Castling** is encoded as `O-O` for short castling and `O-O-O` for long castling.

Likewise, final states are implicit: 
- A combination of `in_check: true` and an empty move list means that the current player has been checkmated, since they have no legal moves.
- If `in_check: false` and the move list is still empty, a draw has been reached. This includes all possible draw causes (threefold repetition, 50-move rule, insufficient material, or stalemate). A way to determine the exact cause of draw will  be added in some future version :)