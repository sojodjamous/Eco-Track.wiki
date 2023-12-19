



 

 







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
