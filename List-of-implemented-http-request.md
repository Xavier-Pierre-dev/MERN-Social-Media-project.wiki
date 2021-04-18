# 🚀 List of implemented http request 🚀

## Post : 
server.js : 
```js
app.use('/api/post', postRoutes);
```

routes > post.routes.js
```js
router.get('/', postController.readPost);
router.post('/', upload.single("file"), postController.createPost);
router.put('/:id', postController.updatePost);
router.delete('/:id', postController.deletePost);
router.patch('/like-post/:id', postController.likePost);
router.patch('/unlike-post/:id', postController.unlikePost);

// comments
router.patch('/comment-post/:id', postController.commentPost); // patch send to http://localhost:5000/api/post/comment-post/:id
router.patch('/edit-comment-post/:id', postController.editCommentPost);
router.patch('/delete-comment-post/:id', postController.deleteCommentPost);
```
___
### Explaination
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

____
____
## User : 
server.js :
```js
app.use('/api/user', userRoutes);
```

routes > user.routes.js :
```js
//auth 
// appel la fonction signUp présente dans auth.controller.js
// donc quand : requet post "chemin_web_site"/api/user/register
router.post("/register", authController.signUp);
router.post("/login", authController.signIn);
router.get("/logout", authController.logout);

//user display: 'block'
// appel la fonction getAllUsers présent dans user.controller.js
// avec router (app.use('/api/user', userRoutes);)
// donc quand : requet get "chemin_site_web"/api/user/
router.get('/', userController.getAllUsers);

router.get('/:id', userController.userInfo);
router.put('/:id', userController.updateUser);
router.delete('/:id', userController.deleteUser);
router.patch('/follow/:id',userController.follow);
router.patch('/unfollow/:id',userController.unfollow);

// upload
router.post("/upload", upload.single("file"), uploadController.uploadProfil);
```
___
## Room_conversation
server.js : 
```js
app.use('/api/message', room_conversation);
```

routes > room_conversation.routes.js : 
```js
//Dans le schéma chaque room correspond à une conversation
router.get('/:id', room_conversation_Controller.readRoom);
router.post('/private', room_conversation_Controller.createRoom_private);

//message
router.patch('/send-message/:id', room_conversation_Controller.sendMessage);
router.patch('/edit-message/:id', room_conversation_Controller.editMessage);
router.patch('/delete-message/:id', room_conversation_Controller.deleteMessage);
```