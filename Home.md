Welcome to the inclass01 wiki!

The API and the web app is written in PHP. We have hosted it on the Amazon AWS.
 
Link: http://ec2-13-59-39-123.us-east-2.compute.amazonaws.com/ 

We have four APIs

1) Sign Up:
   (Route: /api/signup, Complete URL: http://ec2-13-59-39-123.us-east-2.compute.amazonaws.com/api/signup)
   .This API needs the following form data parameters: {fname,lname,email,password,gender,weight,age,address}. once singed-in, it should give the following response.
<i>Example:</i>

    {
    "status": "ok",
    "token": "eyJ0eXAiOiTYV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE1MDM5NTM4ODIsImV4cCI6MTUzNTQ4OTg4MiwianRpIjoiNHpKQ1VCRk55QlJCekhtR05QMDlXdC#sInVTZXIiOjN9.FYvI2vuypAnruSfGAdfxrgXRH2yHkKQUnxZ07qJ58yo",
    "userId": 3,
    "userEmail": "jfo@test.com",
    "userFname": "Joanne",
    "userLname": "Offiara",
    "age": 34,
    "weight": 120,
    "gender": "FEMALE",
    "address": "224 barton creek drive, apt G"
    }


2) Login: (Route: /api/login, Complete URL: http://ec2-13-59-39-123.us-east-2.compute.amazonaws.com/api/login).This API needs the following form data parameters: {email,password}. Once Logged in it will give a response  similar to the show above.

3) Get UserInfo: (Route: /api/myInfo, Complete URL: http://ec2-13-59-39-123.us-east-2.compute.amazonaws.com/api/myInfo) To cal this API we will need the JWT token which we passed in the earlier API's i.e. (either the sign up or the login API). This Token needs to be send in the header. 
<i>Example:</i> Authorization : Bearer {{Token}} 

4) Update User Info:(Route: /api/update/myInfo,  Complete URL : URL: http://ec2-13-59-39-123.us-east-2.compute.amazonaws.com/api/update/myInfo) to call this API we will have need the JWT token and form data.
Required argument: {fname,lname,email,gender,weight,age,address}.