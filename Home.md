# 🚀 MERN PROJECT : Social media project 🚀
![](https://github.com/Xavier-Pierre-dev/MERN-Social-Media-project/blob/main/social-media.JPG?raw=true)
___
## Folder structure 


<div align="center">

![](https://mermaid.ink/svg/eyJjb2RlIjoiZ3JhcGggTFJcbiAgICBBKGNsaWVudCkgLS0-fGh0dHAgcmVxdWVzdHwgQihzZXJ2ZXIpXG4gICAgQiAtLT58aHR0cCByZXNwb25zZXwgQSIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In0sInVwZGF0ZUVkaXRvciI6ZmFsc2V9)
</div>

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

### REST API : Implementation on this project  
#### Server : 
The REST API inside this project are define by the combinaison of files contains inside : 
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
![](https://github.com/Xavier-Pierre-dev/MERN-Social-Media-project/blob/main/doc/mermaid-diagram-2.png?raw=true)

___
#### Client : 
The Client are able to call the REST API inside this project with a __action/reducer__ define by the combinaison of files contains inside : 
* actions
* reducers

![](https://github.com/Xavier-Pierre-dev/MERN-Social-Media-project/blob/main/doc/schema_3.png?raw=true)

if we take the same example than the server for comment a post : 

post.actions.js : 
```js
import axios
// comments
export const ADD_COMMENT = "ADD_COMMENT";
  export const addComment = (postId, commenterId, text, commenterPseudo) => {
    return (dispatch) => {
      return axios({
        method: "patch",
        url: `${process.env.REACT_APP_API_URL}api/post/comment-post/${postId}`,
        data: { commenterId, text, commenterPseudo },
      })
        .then((res) => {
          dispatch({ type: ADD_COMMENT, payload: { postId } });
        })
        .catch((err) => console.log(err));
    };
  };
```

then the file __post.reducer.js__ allow us to store locally the data whose are send back by the http request 

and then we can simply use this method inside our project with : 
```js
      dispatch(addComment(post._id, userData._id, text, userData.pseudo))
        .then(() => dispatch(getPosts()))
```

<div align="center">

![](https://github.com/Xavier-Pierre-dev/MERN-Social-Media-project/blob/main/doc/schema_4.png?raw=true)

Screen-cap from "Modern React with Redux"
</div>


The advantage of this structure is that you can call these methods in any part of the code as long as you import them. 
The code is also very hierarchical and the client/server logic is reflected. 
Because the steps of writing the code can be described in a sequential way, this structure could allow us to generate a part of the code allowing us to save time and gain in productivity.



___

Note : __middleware__ are called directly inside __server.js__ and will be executed before the process we describe here : 
example :  
server.js
```js
app.get('*', checkUser);
app.get('/jwtid', requireAuth, (req, res) => {
    res.status(200).send(res.locals.user._id)
});
```
That's an exemple where every GET http request send to the server will call first the middleware then after continuous normaly like describe before if the user have a valid authentification cookie.