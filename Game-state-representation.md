This is were we will keep track of the way we represent the game state.

The game has a few key moments in which events can take place. These are:

1. start_game
   * In this state players are added to the game, they recieve their start gold and cards when being added.
   * The player who will be king will be set to the first player that is added as soon as the game progresses to the next state
1. rounds_pick_characters_prepare
   * In this state the characters deck is prepared for the selection of characters by the players: if necessary some cards are removed and shown to all players
1. rounds_pick_characters
   * In this state the players pick their characters. The game stays in this state until all players have picked their character
1. turns_call_character
1. turns_begin
1. turns_income
1. turns_general
1. turns_end
1. game_end

