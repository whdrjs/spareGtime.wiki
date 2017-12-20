# How to work Server
This server has two kinds of server.
* Main server
* Chat server

## Main server
Main server receive message from client such as 
* "ACT content distance 1"
* "ACT content star"
* "Roo content time"
Then server connect SQL database and search data.
Case ACT
Server make dataset to one string to send client as a message.
Case Roo
Server find port number of chatting room.
make chat server.
## Chat server
Chat server make users can chat each other.Chat server get port number from main server, and open server using it.

Chat server receive message from chat client and send message to all client in chatting room.

Chat server provide whisper function to client. If client send message using whisper, chat server send message to that client.

# Database

Table

* category

   -It is a table that contains information about the kind of contents.

   ![](https://github.com/whdrjs/gcfriend/blob/master/wiki_image/category.png)

* contents

   -A table with information about stores and events.

   ![](https://github.com/whdrjs/gcfriend/blob/master/wiki_image/contents.png)

* roomlist

   -A table that contains information about the chat rooms that are created each time for each content.

   ![](https://github.com/whdrjs/gcfriend/blob/master/wiki_image/roomlist.png)
						
