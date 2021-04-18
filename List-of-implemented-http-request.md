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
router.patch('/comment-post/:id', postController.commentPost);
router.patch('/edit-comment-post/:id', postController.editCommentPost);
router.patch('/delete-comment-post/:id', postController.deleteCommentPost);
```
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