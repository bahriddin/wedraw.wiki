Client’s Network module consists of 2 parts:
* Network class: creates TCP socket connection, sends request, creates Listener class and starts it in the new thread;
* Listener class:  listens to the server. When receives a new message, it writes to the Network class’s messages (Arraylist) property.

![Network (client)](https://github.com/bahriddin/wedraw/blob/master/blob/img/clientNet.png)

TCP connection is alive for the whole session.

When Model part runs **getMessage()** method:
1. it suspends Listener thread in order to guarantee concurrency;
2. copies collected messages to another ArrayList;
3. empties messages property of the Network;
4. Resumes Listener Thread;
5. Returns copied messages.
