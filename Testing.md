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


 




 

 







Community report

1_ Add Community report:

• API Endpoint: POST /api/communityreports/

• Description: Adds a new communityreports with the provided user_id, , Report type , Description of the report ,TimeStamp ,Location ID ,and photo to this report and finally the reference

// Send a POST request to http://localhost:8080/api/communityreports/

![CMR](https://github.com/sojodjamous/Eco-Track/assets/122357877/bef9a40c-867c-4869-a7b9-b1829429c04a)


2_Get all Community reports

•API Endpoint: GET /api/ communityreports/

•Description: Get all the community reports 

// Send a GET request to http://localhost:8080/api/communityreports

![cmr2](https://github.com/sojodjamous/Eco-Track/assets/122357877/baa68cf2-2da5-4caa-9a15-469459a0ac07)


3_Get Community report with specific id

•	API Endpoint: GET /api/ communityreports/:report_id

•	Description: Get  community reports with specific id

// Send a GET request to http://localhost:8080/api/communityreports/9

![cmr3](https://github.com/sojodjamous/Eco-Track/assets/122357877/0f1fada9-4a33-4222-bf0a-8317a9148bb1)

4-Delete a community report 

•	API Endpoint: Delete /api/communityreports/report_id

•	Description: Delete specific community report with specific id

// Send a DELETE request to http://localhost:8080/api/communityreports/9

![cmr4](https://github.com/sojodjamous/Eco-Track/assets/122357877/4f452f12-58a3-4bc7-a375-027f875af719)

// Replace /9 with the actual report  id you want to delete

5-Edit  a community report 

•	API Endpoint: PUT /api/communityreports/report_id

•	Description: Edit specific community report with specific id

// Send a Edit  request to http://localhost:8080/api/communityreports/10

// Replace /10 with the actual report  id you want to edit


![cmr5](https://github.com/sojodjamous/Eco-Track/assets/122357877/6d5ad104-6615-47e6-ab25-6237e79e2572)


6_Get Community report  or post or educational resource  with specific name or keyword

•	API Endpoint: GET /api/ communityreports/search/:keyword

•	Description: Get  and search community reports with specific keyword 

// Send a GET request to http://localhost:8080/api/communityreports/search/Harassment

![cmr6](https://github.com/sojodjamous/Eco-Track/assets/122357877/0f904acb-24fa-4d99-b75a-6e2416c6a4d6)

Educational resources

1_ Add Educational resources

•	API Endpoint: POST /api/ educationalresources/

•	Description: Adds a new educationalresources with  title and content of  the resource and type of the resource  ,Publication Date  ,and photo to this resource 

// Send a POST request to http://localhost:8080/api/educationalresources/


![er1](https://github.com/sojodjamous/Eco-Track/assets/122357877/f2c78793-0b3d-4446-8b27-7e5f7442dfb0)

2_Get all Educational Resource

•	API Endpoint: GET /api/ educationalresources /

•	Description: Get all the educational resources

// Send a GET request to http://localhost:8080/api/educationalresources/

![er2](https://github.com/sojodjamous/Eco-Track/assets/122357877/78667c64-f5df-42a9-af18-9450e86bd337)

3_Get Educational  resource with specific id

•	API Endpoint: GET /api/ educationalresource/:resource_id

•	Description: Get  educational resource  with specific id

// Send a GET request to http://localhost:8080/api/educationalresources/5


![er3](https://github.com/sojodjamous/Eco-Track/assets/122357877/28af8547-715e-45f3-862a-f240fc0f6c2b)

4-Delete a educational resource 

•	API Endpoint: Delete /api/educationalresource/resource_id

•	Description: Delete specific educational  resource with specific id

// Send a DELETE request to http://localhost:8080/api/educationalresources/5 

// Replace /5  with the actual resource  id you want to delete

![er4](https://github.com/sojodjamous/Eco-Track/assets/122357877/50b1c8b8-0f1d-4d91-b2d1-b48c5bf7dc9e)



5-Edit  a Educational Resource 

•	API Endpoint: PUT /api/educationalresource/resource_id

•	Description: Edit specific educational resource with specific id

// Send a Edit  request to http://localhost:8080/api/educationalresources/6 

// Replace /6  with the actual report  id you want to edit

![er5](https://github.com/sojodjamous/Eco-Track/assets/122357877/6f0aa5fa-65e5-47c6-9798-c577b000d389)

Connections:

1_ Add Connection

•	API Endpoint: POST /api/ connections/

•	Description: Adds a new connection from user that you logged in with to user that with UserId2 and add the content of the message 

// Send a POST request to http://localhost:8080/api/connections/


![con1](https://github.com/sojodjamous/Eco-Track/assets/122357877/37c9407a-c2c9-4c81-a045-a35f4c08f0b7)


2_ Delete Connection with specific id

•	API Endpoint: Delete /api/ connections/:connection_id

•	Description: Delete a connection with a specific id 

// Send a Delete request to http://localhost:8080/api/connections/5



![con2](https://github.com/sojodjamous/Eco-Track/assets/122357877/c7e5f3cf-0862-47c0-8420-9351fe8f2f54)

3_ Get all  Connection that made by user you logged in 

•	API Endpoint: GET /api/ connections/

•	Description: GET a connection that made by user you logged in 

// Send a GET request to http://localhost:8080/api/connections/


![con3](https://github.com/sojodjamous/Eco-Track/assets/122357877/f4c99535-7ca8-4148-81cd-591acbc8b775)

4_ Get  Connection that made by user you logged in with specific user 

•	API Endpoint: GET /api/ connections/

•	Description: GET a connection that made by user you logged in with the user with id =? And get the messages between them
// Send a GET request to http://localhost:8080/api/connections/3



![con4](https://github.com/sojodjamous/Eco-Track/assets/122357877/1efbf06f-1c5b-4601-928e-55a625667b37)

5- Edit Connection that made by user you logged in with specific user 

•	API Endpoint: PUT /api/ connections/:user_id

•	Description: edit a connection that made by user you logged in with the user with id =? 

// Send a PUT request to http://localhost:8080/api/connections/3

![con5](https://github.com/sojodjamous/Eco-Track/assets/122357877/8e8231e4-524f-4d17-be3d-18b51db11f93)
