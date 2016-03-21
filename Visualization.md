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
     Player A                            Player B                            Player C
        |                                   |                                   |
        |                                   |                                   |
        |                                   |                                   |
        ▼                                   ▼                                   ▼
    Server 1 or 2 or 3 or 4 or 5 or 6 or 7 or 8 or 9 or 10 or 11 or 12 or 13 or ... or ∞
        |                                   |                                   |
        |                                   |                                   |
        |                                   |                                   |
        ▼                                   ▼                                   ▼
   +----------------------------------------------------------------------------------------+
   | worldA                               worldB                             worldC         |
   | worldA_nether                        worldB_nether                      worldC_nether  |
   | worldA_the_end                       worldB_the_end                     worldC_the_end |
   +----------------------------------------------------------------------------------------+