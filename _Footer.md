User

Get All Users

•	API Endpoint: GET /api/users

•	Description: Retrieves a list of users with their usernames, scores, and user photos.

// No request body needed for GET request

At first you must log in to make you can see all user

![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/8ee943e4-6f2c-437a-b440-e86690fe75b7)

// Send a GET request to http://localhost:8080/api/users
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/6356edb9-8d7e-4cc7-b0e7-9e19bcdd1246)
2. Add User

•	API Endpoint: POST /api/users

•	Description: Adds a new user with the provided username, password, email, user photo, profile photo, and score.

// Send a POST request to http://localhost:8080/api/users
{ 

"Username": "mohammad rami",

  "Password": "Password123",

  "Email": "mohammad.kh@example.com",

  "user_photo": "url_to_user_photo",

  "profile_photo": "url_to_profile_photo",

  "score": 100,

  "location":"rammallah"

}

![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/bed1e247-8489-4843-9f25-fabf39b65465)


3. Delete User

•	API Endpoint: DELETE /api/users

•	Description: Deletes the user with the specified ID that logged in

// Send a DELETE request to http://localhost:8080/api/users
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/805aab48-cbc3-41bb-907c-c8fff7292671)


 
4. Get User by ID

•	API Endpoint: GET /api/users/getusers

•	Description: Retrieves details of the user with the specified ID that logged in


 
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/657ce3d3-87a6-4251-a261-f359c7f72047)



5. Edit User

•	API Endpoint: PUT /api/users

•	Description: Edits the details of the user with the specified ID that logged in.

// Send a PUT request to http://localhost:8080/api/users



{
 
"Username": "sojod khamalan",

  "Password": "Password123",

  "Email": "sojod.kham@example.com",

  "user_photo": "url_to_user_photo",

  "profile_photo": "url_to_profile_photo",

  "location":"azmoot"


}

![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/2d4cabfd-39c1-4104-b7e3-f464201e2a1b)


 
6. User Login

•	API Endpoint: POST /api/users/login

•	Description: Authenticates the user based on the provided email and password and returns a JWT token.

// Send a POST request to http://localhost:8080/api/users/login

{

  "Email": "mohammad.kham@example.com",

  "Password": "Password123"

}

![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/0449223e-4ff6-4277-88d1-17b359a1d6f1)


 

7. User Logout

•	API Endpoint: POST /api/users/logout


•	Description: Logs out the user and clears the access token cookie.

// Send a POST request to http://localhost:8080/api/users/logout

// No request body needed for logout
 
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/363aa44e-1c68-49fc-a0b9-30d72f843bee)




Posts

1-Get All posts 

•	API Endpoint: GET /api/posts

•	Description: Retrieves a list of posts with post id , user that add post, userphoto,user_photo,content of post ,location ,time of add post , source,environmental data 

// No request body needed for GET request

// Send a GET request to http://localhost:8080/api/posts

 
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/e1f20f4f-13eb-45bb-b7b5-3878f503737f)


2- Get all post for specific user 

•	API Endpoint: GET /api/:user_id/:post_id

•	Description: Retrieves a list of posts the posted by user_id : post_id,user_id,Username,comment count,content,photo,environmental_data,scores ,time, location, like_count.


Get post that posted by user_id

http://localhost:8080/api/posts/:user_id/:post_id

![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/10ec5054-f357-4d75-91b2-419e9734585a)


 





3. Add post

•	API Endpoint: POST /api/posts

•	Description: Adds a new post with the provided user_id, , content of post,sources , environmental data ,location,photo if exist and ensure that the user write the post is logged in

// Send a POST request to http://localhost:8080/api/posts
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/47b45cff-a6b8-41f0-a232-b6e054d944c4)


 
 4-Delete a post 

•	API Endpoint: Delete /api/posts/:post_id

•	Description: Deletes the post  with the specified post id.

// Send a DELETE request to http://localhost:8080/api/posts/30

![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/4c596d18-da4e-425c-8b52-b72a30847450)


5. Edit post

•	API Endpoint: PUT /api/posts/post_id

•	Description: Edits the content of the post with the specified post id.

// Send a PUT request to http://localhost:8080/api/posts

 
{
 

        "CommentText": "updated Comment text for post 24."


}

![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/57a6470e-8617-4b3f-93db-3dfc1402d146)

comments

1-Get All comments for the id that logged in

•	API Endpoint: GET /api/comment

•	Description: Retrieves a list of comments that user comment it to all posts // No request body needed for GET request

// Send a GET request to http://localhost:8080/api/comment

  
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/15bc4a7e-735d-4652-93b3-776d09cb7848)





2- Get all comment for specific post 

•	API Endpoint: GET /api/comment/post/:id

•	Description: Retrieves a list of comments of specific post with their usernames, userphoto,comment content,comment date, comment id,user id , post id .

// No request body needed for GET request

// Send a GET request to http://localhost:8080/api/comment/post/:id
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/c36a12a4-8724-4225-a268-558026bda2c2)



 

3. Add comment

•	API Endpoint: POST /api/comment

•	Description: Adds a new comment with the provided user_id, post_id, comment text, and ensure that the user write the comment is logged in
// Send a POST request to http://localhost:8080/api/comment

 
{
 

 "user_id":8,

 "post_id":30,

 "CommentText":"my first comment"

}
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/93430db3-670e-4d54-9c58-c1827398d36d)

 
4-Delete a comment
 
•	API Endpoint: GET /api/comment/comment_id

•	Description: Deletes specified comment but make sure that user log in
 
// Send a DELETE request to http://localhost:8080/api/comments/26

// Replace /26 with the actual comment id you want to delete
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/ed29d8f4-f8b0-40c2-af1d-291aea0bc38b)



 


5. Edit comment

•	API Endpoint: PUT /api/comment/comment_id

•	Description: Edits the content of the comment with the specified comment id for user logged in

// Send a PUT request to http://localhost:8080/api/comments/:id

{
 

 
 "CommentText":"updated first comment"

}
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/c3e226a6-6dc6-4421-9a8d-eb7623c056d7)

Alert

Get all alert for this user

•	API Endpoint: GET /api/alert

•	Description: Retrieves a list of alerts with their user_id, user name post_id,content,photo of user and photo of post, location,time of post , and source of it and envieromental data  and if it seen or not .

![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/fc975302-0546-4239-9afd-c78df08558e9)



 
Get alert by id

•	API Endpoint: GET /api/alert/:id

•	Description: Retrieves a specific alert with its user_id, user name post_id,content,photo of user and photo of post, location,time of post , and source of it and envieromental data  and if it seen or not .

![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/925a1f4a-14dd-4c80-978b-269a7c53d669)

Likes 

1-Get all likes for this post


API Endpoint: GET /api/likes/:post_id

Description: Retrieves the likes count of specific post 

![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/d505f4b5-ea36-49e3-a916-eeee5509dcda)


 


2- Add like

•	API Endpoint: POST /api/like/

•	Description: Adds a new like with the provided user_id, post_id and ensure that the user write the comment is logged in
// Send a POST request to http://localhost:8080/api/like/


![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/924dff94-0248-41fe-ad60-aa0c8c299fcc)



 
3-Delete a like 

•	API Endpoint: Delete /api/like/post_id

•	Description: Deletes like for a specific post and make sure that user log in 

// Send a DELETE request to http://localhost:8080/api/like/24

// Replace /24 with the actual like id you want to delete
![image](https://github.com/sojodjamous/Eco-Track/assets/108171918/7b50be68-5acc-4a92-8828-20a7388f585d)


 




 

 





