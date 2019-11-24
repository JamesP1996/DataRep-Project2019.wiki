# Technical Diagram
![Technical Diagram](https://i.imgur.com/6dX1L2D.png)


***
1. Server sends express requests to grab/send info to Database on MongoDB Atlas 
Creates a Game Model Schema. Creates an API with relevant links for other sources to connect to (In this Case React/Postman)
Handles all Requests and continually interacts with Atlas DB in cloud.

2. React Client grabs/send data to server to handle while offering a user friendly UI for the usage of anyone despite technical expertise. 

Most Requests are handled using Axios on Client Side and Express on Server Side.