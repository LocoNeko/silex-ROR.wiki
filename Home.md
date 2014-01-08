Welcome to the silex-ROR wiki!

This project aims at making a fully playable online version of the board game "The Republic of Rome" published by Valley Games (originally by Avalon Hill). It uses the [Silex Framework](http://silex.sensiolabs.org/) and is written mostly in PHP.

# The Goal :
* A full implementation of all the game features, without relying on any external tool
* The possibility to chose between Scenarios and to play with Optional rules
* An in-game text based chat, including private chat between players

# The tools :
* Silex Framework
* Twig template engine, which is the default for Silex
* MySQL database (though the use of PDO should make migration to another engine easy)
* Jason Grime's [Simple User](https://github.com/jasongrimes/silex-simpleuser?source=cc)for registration and authorisation

The following will probably need to be implemented but is currently out of my skillset :

    Proper ORM like Doctrine 2, so changes to a "Game" object is reflected in the database
    Some kind of auto-refresh / long-polling technique to update a user's browser as soon as the Game object or the log changes through other users' input. (e.g. : While you are waiting for other players to take their turn you can only watch the game, but once it's your turn, the interface accepts your inputs)
