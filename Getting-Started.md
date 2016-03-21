##Player Flow
 Usually, in a normal Minecraft server, player flow is like this:
```ruby
                               Player A
                                  |
                                  |
                                  |
                                  ▼ 
                              Server 1
                                  |
                                  |
                                  |
                                  ▼ 
                               World 1
```
 With the old way of distributing players, a single machine gets filled up with players very quickly, and will crash at a certain amount of concurrent players online.

 Let's visualize a smarter way to distribute players. In Minecraftly, it's like this:
```ruby
                               Player A
                                  |
                                  |
                                  |
                                  ▼ 
                       Server 1 or 2 or 3 or ∞
                                  |
                                  |
                                  |
                                  ▼ 
                               World A
```
 As you can see, in this method, it doesn't matter which server brings player his/her own world when they log in, as long as the one server serves the correct world to the correct player at that correct moment.
 
 You will then ask: The visualization above shows one player and one world. What about multiple players at the same time? Here you go:
```ruby
     Player A          Player B          Player C          Player D          Player E
        |                 |                 |                 |                 |
        |                 |                 |                 |                 |
        |                 |                 |                 |                 |
        ▼                 ▼                 ▼                 ▼                 ▼
    Server 1 or 2 or 3 or 4 or 5 or 6 or 7 or 8 or 9 or 10 or 11 or 12 or 13 or ... or ∞
        |                 |                 |                 |                 |
        |                 |                 |                 |                 |
        |                 |                 |                 |                 |
        ▼                 ▼                 ▼                 ▼                 ▼
   +----------------------------------------------------------------------------------+
   |                                                                                  |
   | World A           World B            World C           World E           World F |
   |                                                                                  |
   +----------------------------------------------------------------------------------+
```
 How do I store world A, B, C, D, E, and F for the respective players and load them as fast as possible, using traditional way of saving worlds on disk?
 
 The answer is to have all servers using the same "global worlds" folder, storing all the worlds for the respective player there.
 
 For multiple servers to "share the same folder", the simpliest way is to use NFS (Network File System) server.