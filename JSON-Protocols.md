### Queuing up for a game  
When the player wants to queue up for a game, the client must emit an event called `queue_for_game` which sends a JSON message with the following structure: 
   
`{player_id: "p_1lfo9v4kd0", course: "CPEN321"}`  
  
where the `player_id` is `p_xxxxxxxxxx`, `p` indicating the string represents a player and the 10 `x`s are unique to that player.
