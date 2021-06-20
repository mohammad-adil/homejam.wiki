                                                Welcome to the HomeJam
 This is an API documentation for the Project:
 We have the following API's Working
   1. Create User.
   2. Login User.
   3. Create Class
   4. Delete Class


>   Create User.

 End Point: /register

 Request Type: POST

 Data to be sent:

  {
    "name":"Shah Adil",
    "email":"shat@shah.com",
    "password":"shah@123",
   "phone":"7878787878",
      "role": "student"
    }




> Login User

 End Point: /login

 Request Type: POST

 Data:

    { 
     "email":"shat@shah.com",
     "password":"shah@123"
    }



 > Create Class

 End Point: createClass

 Request Type: POST

 data:

 {
     "CLASS_NAME":"Node JS",
     "INSTRUCTOR":"Shah3zhfe" // UID of the instructor

}



  > Delete Class

     End Point: /deleteClass

     Request Type: DELETE

    Data:

   {
    "CLASS":"Nodej80mg"// UID of Class
   }
    



