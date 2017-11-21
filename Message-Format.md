**Message** is the class of the transmission unit in the project. Each message object consists of four objects:

* respective a username (String)
* message ID (int)
* message type (int)
* object representing content (Serializable). 

Since the content is a generic serializable type, the Message class is quite flexible that can store diverse information. Since the Message class itself is also serializable, we can easily transmit a Message object through Sockets.