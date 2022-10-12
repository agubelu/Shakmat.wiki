# API endpoints
Shakmat deploys the following endpoints:
* [POST /games](#post--games)
* [GET /games/<game_id>](#get--games--game-id-)
* [DELETE /games/<game_id>](#delete--games--game-id-)
* [POST /games/<game_id>/move](#post--games--game-id--move)
* [GET /games/<game_id>/move_suggestion](#get--games--game-id--move-suggestion)

## POST /games
Creates a new game.

**URL parameters:** None

**Request body:** Optionally, a JSON with the following format: `{"fen": "xxxxxxx"}` to start the game from the position defined in a [FEN string](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation). If it's not provided, the game will start from the standard position.

**Response fields:**
- *key*: String used to identify the game in subsequent requests
- *turn_info*: See [GET /games/<game_id>](#get-gamesgame_id).

**Sample response:**
```json
{
  "key": "FrG5X1bI1Ly3G4c",
  "turn_info": {
    "color": "White",
    "in_check": false,
    "moves": [
      "g1h3",
      "g1f3",
      [...]
      "a2a3",
      "a2a4"
    ],
    "turn_number": 1
  }
}
```

## GET /games/<game_id>

Retrieves information about the current turn in a game.

**URL parameters:**
- *game_id*: Game identifier, as returned by [POST /games](#post-games)

**Request body:** None

**Response fields:**
- *turn_info*: Information about the current turn:
    - *color*: Player to move
    - *in_check*: Whether the player to move is currently in check
    - *turn_number*: Current [full turn](https://www.chess.com/terms/chess-turn) in the game
    - *moves*: list of legal moves in the current turn (see [move encoding](#move-encoding))

**Sample response:**

```json
{
  "turn_info": {
    "color": "White",
    "in_check": false,
    "moves": [
      "g1h3",
      "g1f3",
      [...]
      "a2a3",
      "a2a4"
    ],
    "turn_number": 1
  }
}
```

## DELETE /games/<game_id>

Deletes a current game from the server.

**URL parameters:**
- *game_id*: Game identifier, as returned by [POST /games](#post-games)

**Request body:** None

**Response fields:** None

Returns 204 No Content if the game has been deleted, or 404 Not Found if no such game exists in the server.

## POST /games/<game_id>/move

Submits a move to the specified game.

**URL parameters:**
- *game_id*: Game identifier, as returned by [POST /games](#post-games)

**Request body:** A JSON with the following format: `{"move": "xxxx"}`, where `xxxx` is one of the legal moves in the position (see [GET /games/<game_id>](#get-gamesgame_id) and [move encoding](#move-encoding-and-final-states))

**Response fields:**
- *turn_info*: Status of the game after the submitted move has been made, following the [previously shown format](#get-gamesgame_id).

**Sample response:**
```json
{
  "turn_info": {
    "color": "Black",
    "in_check": false,
    "moves": [
      "g7h6",
      "g7f8",
      [...]
      "a7a5",
      "a7a6"
    ],
    "turn_number": 4
  }
}
```

## GET /games/<game_id>/move_suggestion

Asks the engine to evaluate the current position and find the best possible move.

**URL parameters:**
- *game_id*: Game identifier, as returned by [POST /games](#post-games)

**Query parameters:**
- *depth=N*: Limits the engine evaluation to N [plies](https://en.wikipedia.org/wiki/Ply_(game_theory)) in the future.
- *move_ms=X*: Limits the amount of time that the engine has to evaluate the position.
- *total_ms=X*: Informs the engine that it has X milliseconds left for the remainder of the game. The engine will use the fraction of that time that it deems appropriate to evaluate the position and return a response.

An example of a request using these query parameters would be: `GET /games/some_game_id/move_suggestion?depth=20&move_ms=2500`

At least one parameter must be provided, to limit the search in some way. **If both depth and time restrictions are present**, the engine will return a response when the first of either restrictions is reached.

`move_ms` **always overrides** `total_ms` if both are present.

**Response fields:**
- *eval*: Engine's evaluation of the current position if the suggested move is played (see [evaluation details]()).
- *move*: Best move in the position according to Shakmat.

**Sample response:**
```json
{
  "eval": "+0.96",
  "move": "g1f3"
}
```