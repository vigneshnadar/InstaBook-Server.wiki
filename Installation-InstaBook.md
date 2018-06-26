Overview: InstaBook is a search engine for books
Technologies used: MEAN STACK

1.   Installing and running the angular front end
a.   Clone the repo using
      git clone https://github.com/vigneshnadar/InstaBook.git

b.    go to project folder in terminal and type 'npm install'
      this installs all the dependencies
c.   To start the application type 'ng serve'
d.   Open the application in your browser
     http://localhost:4200/


2. Installing the nodejs and mongoose backend
a.   git clone https://github.com/vigneshnadar/InstaBook-Server.git
b.    go to project folder in terminal and type 'npm install'
      this installs all the dependencies
c.   To start the application type 'node serve.js'
d. The server will be listening on port 4000
   http://localhost:4000/

DB SCRIPTS: MONGODB
1. In the terminal type mongod
2. Start an instance by typing mongo
3. use course-manager-db
4. Scripts to insert user roles
db.user.insert({'username': 'alice', 'password': 'alice','admin':false,'isauthor':false})
db.user.insert({'username': 'bob', 'password': 'bob','admin':false,'isauthor':false})
db.user.insert({'username': 'charlie', 'password': 'charlie','admin':false,'isauthor':true})
db.user.insert({'username': 'dan', 'password': 'dan','admin':false,'isauthor':false})
db.user.insert({'username': 'admin', 'password': 'admin','admin':true,'isauthor':false})



