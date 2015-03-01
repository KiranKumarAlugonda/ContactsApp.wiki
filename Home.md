**Angular js App from scratch:**
1.Settting up the project:

i)Checking whether node and bower installed on PC.
node --version  backend package
bower --version  front end  package manager
 if not install them

We use express which is a server side framework.
create a folder contacts and install express in that folder.
>>npm install express

after that we change the bowerrc file
first create  a file .bowerrc and in that file mention the folder structure to install the dependencies:

{
“directory”:”public/lib”
}

ii)Creating two folder views and src in public folcer.

2.Running server

>>create file server.js
in that create a simple server

var express = require('express'),
     app = express();
     
app 
    .use(express.static('./public'))
    .get('*', function(req,res){
       res.sendfile('public/main.html');      
    })
    .listen(3000);

create a main.html file:
<html>
<head>
<title>
    Contacts</title>
    <base href='/'>
</head>
    <body>
    <div class="container">
       <div class="page-header">
         <h1>Contacts</h1>
        
        </div>    
        
    </div>
    
    
    </body>

</html>


>>to make server to restart the server automatically when ever we change the server file 
install nodemon
npm install -g nodemon

>>we can run the server :
nodemon server.js

installing nodemon

sudo npm install  -g nodemon 

after installing this you can run the app.

using :

nodemon server.js

>>Including bootswatch in the app


flatly theme into the project.

