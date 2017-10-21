Here you will find information on the different classes and functions used.

# Classes
### `QueueOfTiles(MaxSize)`
Parameters: MaxSize (integer)

Generates a tile queue, with length `MaxSize`, from which the player's tiles are drawn and placed in their hands.

 * **`QueueOfTiles.IsEmpty(self)`**

Returns True if the `TileQueue` is empty, or False if not.

 * **`QueueOfTiles.Remove(self)`**

Unless the empty, modifies the `TileQueue` by removing tiles from the beginning of the list.

 * **`QueueOfTiles.Add(self)`**

Adds random tiles to the end of the `TileQueue`, sourced from the `TileLibrary` possible tiles.

 * **`QueueOfTiles.Show(self)`**

Prints the contents of the `TileQueue` on screen.

# Functions
### `CreateTileLibrary()`
Generates the list of tiles available for use in the game.

### `CreateTileDictionary()`
Generates a variable containing the weight of each tile using the `dict()` type to assign each tile a value individually.

### `DisplayTileValues(TileDictionary, AllowedWords)`
Parameters: TileDictionary (Dictionary), AllowedWords (List)

When called, prints each tile in the `TileDictionary` and its weight.

### `GetStartingHand(TileQueue, StartHandSize`)
Parameters: TileQueue (List), StartHandSize (Integer)

Generates the player's starting hand, sourcing tile from the `TileQueue` and filling it until reaching the value of `StartHandSize`.

### `LoadAllowedWords()`
Loads the dictionary file of allowed words and adds its contents to a list.

### `CheckWordIsInTiles(Word, PlayerTiles)`
Parameters: Word (String), PlayerTiles (List)
Checks that each letter of the player's word is present in the player's hand of tiles. The number of letters missing are totaled, and if they are greater than the number of wildcards held, the check fails.

### `CheckWordIsValid(Word, AllowedWords)`
Parameters: Word (String), AllowedWords (List)

Compares the player's word with the dictionary list, stopping upon finding a match. If no match is found, the word is invalid.

### `AddEndOfTurnTiles(TileQueue, PlayerTiles, NewTileChoice, Choice)`
Parameters: TileQueue (List), PlayerTiles (List), NewTileChoice (Integer), Choice (String)

Adds tiles from the `TileQueue` to the player's hand (`PlayerTiles`) depending on their `NewTileChoice`:
1. Replaces the same number of tiles used in the player's word (`Choice`)
1. Replaces three tiles
1. Replaces the same number of tiles used in the player's word (`Choice`), plus three
1. Replaces no tiles

### `FillHandWithTiles(TileQueue, PlayerTiles, MaxHandSize)`
Parameters: TileQueue (List), PlaterTiles (List), MaxHandSize (Integer)

Refills the player's hand (`PlayerTiles`) with tiles from the `TileQueue` until reaching the `MaxHandSize`.

### `GetScoreForWord(Word, TileDictionary)`
Parameters: Word (String), TileDictionary (Dictionary)

Calculates the points value for the player's `Word`, taking into account the length and individual tile values found in `TileDictionary`.

### `UpdateAfterAllowedWord(Word, PlayerTiles, PlayerScore, PlayerTilesPlayed, TileDictionary, AllowedWords)`
Parameters: Word (String), PlayerTiles (List), PlayerScore (Integer), PlayerTilesPlayed (Integer), TileDictionary (Dictionary), AllowedWords (List)

Updates the player's hand of tiles (`PlayerTiles`) by removing the tiles they have used. Also updates the player's score (`PlayerScore`) with value of their word.

### `UpdateScoreWithPenalty(PlayerScore, PlayerTiles, TileDictionary)`
Parameters: PlayerScore (Integer), PlayerTiles (List), TileDictionary (Dictionary)

Reduces the player's final score (`PlayerScore`) by the value of the remaining tiles in their hand (`PlayerTiles`).

### `GetChoice()`
Prompts the player to play a word or make a menu choice.

### `GetNewTileChoice()`
Prompts the player for their choice regarding receiving new tiles.

### `DisplayTilesInHand(PlayerTiles)`
Parameters: PlayerTile (List)

Prints the contents of the player's hand (`PlayerTiles`).

### `HaveTurn(PlayerName, PlayerTiles, PlayerTilesPlayed, PlayerScore, TileDictionary, TileQueue, AllowedWords, MaxHandSize, NoOfEndOfTurnTiles)`
Parameters: PlayerName (String), PlayerTiles (List), PlayerTilesPlayed (Integer), PlayerScore (Integer), TileDictionary (Dictionary), TileQueue (List), AllowedWords (List), MaxHandSize (Integer), NoOfEndOfTurnTiles (Integer)

Initiates the player's (`PlayerName`) turn, printing the player's hand of tiles (`PlayerTiles`) and prompting for input with menu choices. Validates player's entry and updates their `PlayerTiles` and `PlayerScore` appropriately, refilling the `TileQueue` where necessary.

### `DisplayWinner(PlayerOneScore, PlayerTwoScore)`
Parameters: PlayerOneScore (Integer), PlaterTwoScore (Integer)
Compares the player's scores and prints the appropriate message.

### `PlayGame(AllowedWords, TileDictionary, RandomStart, StartHandSize, MaxHandSize, MaxTilesPlayed, NoOfEndOfTurnTiles)`
Parameters: AllowedWords (List), TileDictionary (Dictionary), RandomStart (Boolean), StartHandSize (Integer), MaxHandSize (Integer), MaxTilesPlayed (Integer), NoOfEndOfTurnTiles (Integer)

Begins the game, declaring scores, the tile queue and starting hands.

### `DisplayMenu()`
Prints the main menu, but does not prompt the user for any input.

### `Main()`
Initiates the program.