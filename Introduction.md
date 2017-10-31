> **MAIN GOAL**
    
   ##  Help Gachon Univ students to make good use of spare time together!
![](https://github.com/whdrjs/gcfriend/blob/master/activity_sparetime.png)
***
> **KEY FEATURES(ADVANTAGES)**
         
    * Provide information about activities like singing room, billiard room, cafe ,etc,
      surrounded by Gachon university in spare time. 
    * Matching peoples who have same preference to activities and same spare time , 
      so they spend spare time to together.
    * Reflect user's priority(likes price, review grade, distance ) to select the store.
      
***
> **MEMBER INFORMATION**

    - Name : Kim Jong Keon

    e-mail : jkeon72@gmail.com
  
    front-end : Event - Set client event

    - Name : Lee Ye Ji

    e-mail : yejile717@gmail.com

    front-end : GUI -Make GUI 

    - Name : Son Min Wook

    e-mail : desepticon@naver.com

    Back-end : DataBase - Direct database structure

    - Name : Son Seng Beom
  
    e-mail : asdfghjkkl11@naver.com

    Back-end : Server - Connect open API & Give service 


***
> **TECHNOLOGY**

    * Chatting Room
      -Server perspective :
      The server first calls socket () to open a socket to accept chat participants.
      Add a constraint. 
      ex) If less than 4 users are accepted, the chat room will be deleted.
      When a random client makes a request to participate in a chat, adds it to the chat participation list, and 
      performs a function of broadcasting to clients participating in the chat.
      Print characters received from the user.

     -Client perspective
     - create ID
     - Create a client socket
     - Connect to the specified address
     - Send the message to SERVER using OutputStream
     - Force termination

    * GUI 
    - Create an interface through the JAVA GUI.
      - Make Chatting room, Event notification window, Content.
    - How to implement 
     - Finding the Principal to Generate the Event
     - Select the event type that corresponds to the event subject
     - Register the event
     - Implement a handler to handle the event

    * Database
    - Use the database to store 
     - member information 
     - content
     - event service
    - Interacting with java and Mysql to store information
    - Use the priority queue to show the Top5 to the user according to priority

    * Manager
    - Create a special account to make it manageable
    - Manager can control chatting room. 
    - Managing the event notifies the users of the event.
    - Create an if statement in the settings to upload events or change the chat window so the operator can make changes

***

> **TIMELINE**

![](https://raw.githubusercontent.com/whdrjs/gcfriend/309e0557400e4f3a5096d36bfc9d6c1fbd6b63a6/TimeLine_1.png)

***
