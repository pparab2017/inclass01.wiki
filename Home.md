# Welcome to the inclass01 wiki!

The API and the web app is written in PHP. We have hosted it on the Amazon AWS.
 
Link: http://ec2-13-59-39-123.us-east-2.compute.amazonaws.com/ 

***

### We have four APIs 
1. **Sign Up:** 
   (Route: /api/signup, Complete URL: http://ec2-13-59-39-123.us-east-2.compute.amazonaws.com/api/signup)
   .This API needs the following form data parameters: {fname,lname,email,password,gender,weight,age,address}. once singed-in, it should give the following response.

**Example:**
`{
    "status": "ok",
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE1MDM5NTM4ODIsImV4cCI6MTUzNTQ4OTg4MiwianRpIjoiNHpKQ1VCRk55QlJCekhtR05QMDlXdCIsInVzZXIiOjN9.FYvI2vuypAnruSfGAdfxrgXRH2yHkKQUnxZ07qJ58yo",
    "userId": 3,
    "userEmail": "jfo@test.com",
    "userFname": "Joanne",
    "userLname": "Offiara",
    "age": 34,
    "weight": 120,
    "gender": "FEMALE",
    "address": "224 barton creek drive, apt G"
}
}
`
1. **Login:** (Route: /api/login, Complete URL: http://ec2-13-59-39-123.us-east-2.compute.amazonaws.com/api/login)
   .This API needs the following form data parameters: {email,password}
1. **Get UserInfo:** 
1. **Update User Info:**