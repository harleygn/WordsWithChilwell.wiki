# Classes and functions
Here you will find information on the different classes and functions used.

## Classes
### `QueueOfTiles(MaxSize)`

Generates a tile queue, with length _MaxSize_, from which the player's tiles are drawn and placed in their hands.

## Functions
### `CreateTileLibrary()`

Generates the list of tiles available for use in the game.

### `CreateTileDictionary()`

Generates a variable containing the weight of each tile using the `dict()` type to assign each tile a value individually.

### `DisplayTileValues(TileDictionary, AllowedWords)`

When called, prints each tile in the `TileDictionary` and its weight.

### `GetStartingHand(TileQueue, StartHandSize`)

Generates the player's starting hand, sourcing tile from the `TileQueue` and filling it until reaching the value of `StartHandSize`.

### `LoadAllowedWords()`

Loads the dictionary file of allowed words and adds its contents to a list.

### `CheckWordIsInTiles(Word, PlayerTiles)`

Checks that each letter of the player's word is present in the player's hand of tiles. The number of letters missing are totaled, and if they are greater than the number of wildcards held, the check fails.

### `CheckWordIsValid(Word, AllowedWords)`

Compares the player's word with the dictionary list, stopping upon finding a match. If no match is found, the word is invalid.

### `AddEndOfTurnTiles(TileQueue, PlayerTiles, NewTileChoice, Choice)`

Adds tiles from the `TileQueue` to the player's hand (`PlayerTiles`) depending on their `NewTileChoice`:
1. Replaces the same number of tiles used in the player's word (`Choice`)
1. Replaces three tiles
1. Replaces the same number of tiles used in the player's word (`Choice`), plus three
1. Replaces no tiles

### `FillHandWithTiles(TileQueue, PlayerTiles, MaxHandSize)`

Refills the player's hand (`PlayerTiles`) with tiles from the `TileQueue` until reaching the `MaxHandSize`.