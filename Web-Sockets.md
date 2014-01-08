The solution used is Ratchet (PHP), but socket.io was also considered

Ratchet instructions can be found : [here](http://socketo.me/docs/push)

_Note on ZMQ install_ : add /etc/php5/cli/conf.d/20-zmq.ini and restart php5-fpm

The following 4 files were created/modified :

**/bin/push-server** : This is the server, to be run from the command line. It has the port, the callback function, and calls the PUSHER class

**/Ratchet/Pusher.php** : The class called by the server, which subscribes to the connection and has the function onAction($entry) used to broadcast data to all clients

**ROR/Action.php** has been modified to send data when something happens.

**views/layout.twig** has been modified to connect to the web socket, and handle the client-side subscription and action (which should conditionally reload the page)

**TO DO** : The data sent is a list of {user_id}. If a user_id is in a list, it means the data just sent has an effect on that user's game state (his screen should be refreshed).

The pusher has a game_id, so only clients connected to this game can push and pull changes affecting it. Basically, other games can go on, this won't affect the state of those clients.