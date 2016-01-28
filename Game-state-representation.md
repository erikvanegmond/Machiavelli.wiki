This is were we will keep track of the way we represent the game state.
The states depend on several factors: the general state and the current player. So when a GameState is updated the state may change, or the current player may change

## The states
The game has a few key moments in which events can take place. These are:

1. start_game
   * In this state players are added to the game, they receive their start gold and cards when being added.
   * The player who will be king will be set to the first player that is added as soon as the game progresses to the next state
1. rounds_pick_characters_prepare
   * In this state the characters deck is prepared for the selection of characters by the players: if necessary some cards are removed and shown to all players
1. rounds_pick_characters
   * In this state the players pick their characters. The game stays in this state until all players have picked their character
1. turns_order_players
   * Order the players by their chosen characters
1. turns_call_character
   * Call the player, set current player to the player whose characters turn it is
1. turns_begin
   * Events that happen in the beginning of the turn happen now. Check if player is killed, stolen from, etc
1. turns_income
   * Receive income: 2 coins or draw 2 cards and pick one
1. turns_general
   * Build, use special abiliy of characters/buildings, ...
1. turns_end
   * Events that happen after a turn happen now, such as paying the tax collector
1. game_end
   * The points are counted and a winner is declared

## The state transitions

* start_game **to** rounds_pick_characters_prepare
* rounds_pick_characters_prepare **to**
* rounds_pick_characters **to** turns_order_players
* turns_order_players **to** turns_call_character 
* turns_call_character **to** turns_begin
* turns_begin **to** turns_income
* turns_income **to** turns_general
* turns_general **to** turns_end
* turns_end **to** rounds_pick_characters_prepare
* turns_end **to** game_end




