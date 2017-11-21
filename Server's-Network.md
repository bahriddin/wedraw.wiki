Like client’s Network module this also separated into 2 sections: Receiver and Sender. We utilized **thread-per-connection** architecture as it fits best into our task.  Main Network class creates a ServerSocket object and listens to the port. When any new client connected to the server, it creates runnable Receiver object and starts it in the new thread.

In the Receiver thread, the system checks if the username exists in the Network’s dictionary (<username, messages>). If so, it sends _SHUTDOWN_ type message to the client and rejects the connection. Otherwise, it updates dictionary and creates runnable Sender object and runs it in the other new thread.

![Network (server)](https://github.com/bahriddin/wedraw/blob/master/blob/img/networkServer.png)

When Receiver gets a message from the client, it runs MessageHandler’s (Model) handleMessage() method which returns ArrayList of the Messages. This ArrayList includes messages to be sent to the user(s) because of this update. As each message has a username in this ArrayList, the system appends them to the <username, messages> dictionary. Sender thread checks in every 30 ms if there are messages to send in the dictionary. If so, it sends and clears its own messages from the dictionary. With this technique, we implemented both broadcasting and one-to-one TCP connection.
