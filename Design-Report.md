The first iteration of the game should use CLI interface.
Final version should include a Web interface.

Clasess could be something like:

                                        +--------+
                                        |Board   |
+--------------+      +----------+      +--------+
|  Main        |      | Engine   |------| some?  |
+--------------+------+----------+      +--------+
|  Engine      |      | Board    |      +---------+
+--------------+      | Player   |------| Player  |
                      +----------+      +---------+
                                        | play    |
                                        | action  |
                                        +---------+