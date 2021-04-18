# 🚀 MERN PROJECT : Social media project 🚀
![](https://github.com/Xavier-Pierre-dev/MERN-Social-Media-project/blob/main/social-media.JPG?raw=true)
___
## Folder structure 

<table style="width:100%" align="center" width="100%" >
  <tr>
    <th>Front-End : Client</th>
    <th>Back-End : Server</th> 
  </tr>
  <tr>
    <td>
        <code>

    client
    ├── public
    │    ├── img // contains image & every file useful for the website design
    │        └── icons
    │    └── uploads // contains file contents posted by users of the website
    │        ├── posts // image post inside posts
    │        └── profil // picture profile
    └── src
        ├── config // file configuration for client for this project config=.env 
        │          // because we have only one configuration file for the client
        ├── actions 
        ├── reducers
        ├── components // contains every component use for this project
        ├── pages // contains every page for the website
        ├── routes // define the naviguation route inside the website
        ├── utils // some utility method frequently use for the client
        ├── client.js or index.js //Main for this project
        └── App.js

</code>
</td>
<td>
        <code>

        server
        ├── config // file configuration for server
        ├── controllers
        ├── models
        ├── middleware // authentification method and every middleware mehode
        ├── routes 
        ├── utils // some utility method frequently use for the server
        └── server.js // Main for the server side

</code>
</td>
</tr>
</table>

![](https://mermaid.ink/svg/eyJjb2RlIjoiZ3JhcGggTFJcbiAgICBBKGNsaWVudCkgLS0-fGh0dHAgcmVxdWVzdHwgQihzZXJ2ZXIpXG4gICAgQiAtLT58aHR0cCByZXNwb25zZXwgQSIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In0sInVwZGF0ZUVkaXRvciI6ZmFsc2V9)

<div class="mermaid">

graph LR
    A(client) -->|http request| B(server)
    B -->|http response| A
</div>


<script src="https://cdn.rawgit.com/knsv/mermaid/0.5.1/dist/mermaid.min.js"></script>
<script>mermaid.initialize({startOnLoad:true});</script>

<div class="mermaid">

graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;

</div>
___

<!doctype html>  
<html lang="en">  
   <head>  
      <title>Mermaind Javascript Flow chart Example</title>  
      <script src="https://cdnjs.cloudflare.com/ajax/libs/mermaid/8.0.0-rc.8/mermaid.min.js"></script>  
      <script>mermaid.initialize({startOnLoad:true});</script>  
   </head>  
   <body>  
      <div class="mermaid">  
         graph TD  
         A[Start] --> C{Answer Question?}  
         C -->|Yes| D[Do Something]  
         C -->|No| E[Do Something]  
      </div>  
   </body>  
</html>  
___



### Server : 
#### REST API : How it's work? 

The REST API are define by the combinaison of files contains inside : 
* models
* controllers
* routes 
* server.js

The files __server.js__ will use method inside __routes__. And __routes__ will define the different methods to call for each type of http request we accept. So to be simple when a request match the template define by __server.js__ + __routes__ then a method define inside __controllers__ are called. 

__Example :__ 
For the http request : __patch__ send to `http://localhost:5000/api/post/comment-post/:id` with `http://localhost:5000/` server address we have : 

server.js : 
```js
const postRoutes = require('./routes/post.routes');
app.use('/api/post', postRoutes);
```

routes > post.routes.js : 
```js
const postController = require('./../controllers/post.controller');
router.patch('/comment-post/:id', postController.commentPost);
```

controllers > post.controllers.js : 
```js
module.exports.commentPost = (req, res) => {
// method
}
```

So when the server receive a http request patch `http://localhost:5000/api/post/comment-post/:id` then the method : __commentPost__ inside __post.controllers.js__ are call and it's this method whose will send back an answer. The folder __models__ define each model use inside the project for this example it's __post.model.js__ whose describe the __schema__ describe for __post__ inside our __MongoDB__ database. 


## Test
