# Chess.ChessEngine

Manages the actual Chess game, this is the part that does most of the work for you in terms of the actual game logic.

```cs
public class ChessEngine
```

In order to create a Chess game, you need to create an instance of the ChessEngine class, all of your interactions with the game will be done through this class.

```cs
ChessEngine chessEngine = new ChessEngine();
```

# ChessEngine.inCheck

```cs
public bool inCheck;
```

Defines whether or not the king of the current player is in check.

```cs
if (chessEngine.inCheck) {
    Console.WriteLine("Check!");
}
```

# ChessEngine.pieces

```cs
public Piece[] pieces;
```

An array containing all the pieces on the board, pieces that have been captured will be null.

```cs
foreach (Piece piece in chessEngine.pieces) {
    Console.WriteLine(piece.ToString());
}
```

# ChessEngine.threats

```cs
public Piece[] threats;
```

An array containing all the pieces threatening the current player's king.

```cs
foreach (Piece piece in engine.threats) {
    Console.WriteLine($"Piece number {piece.index} is putting your king in check!");
}
```

# ChessEngine.checkmate

```cs
public bool checkmate
```

Defines whether or not the current player is in checkmate.

```cs
if (chessEngine.checkmate) {
    Console.WriteLine("You lost!");
}
```

# ChessEngine.turnCounter

```cs
public TurnCounter turnCounter;
```

A TurnCounter which keeps track of which player's turn it is.

```cs
Console.WriteLine($"Its player {chessEngine.turnCounter.turn}'s turn!");
```