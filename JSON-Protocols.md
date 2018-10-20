### Queuing up for a game  
When the player wants to queue up for a game, the client must emit an event called `queue_for_game` which sends a JSON message with the following structure: 
   
`{name: "Johnny",\ncourse: "CPEN321", profile_pic: "https://johnny.mah@www.example.com:123/forum/questions/?tag=networking&order=newest#top", rank: 50}`  
