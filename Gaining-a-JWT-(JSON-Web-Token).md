A JWT is needed before most actions are able to be completed. Note: By default, the JSON web token is set to expire in 7 days. This can be updated inside of the `config/waterlock.js` file.

1. Logging in/Creating an account
	- Make a POST request with the email address, a password and the type. The type is an authentication module e.g., [waterlock-facebook-auth](https://github.com/waterlock/waterlock-local-auth), [waterlock-facebook-auth](https://github.com/waterlock/waterlock-facebook-auth). 
	- You let waterlock know that you're using this type by passing it along like `type=local` or `type=facebook`. 
	- If the email isn't found in the database, a new user is automatically created. 
	- If you're using the [waterlock-facebook-auth](https://github.com/waterlock/waterlock-facebook-auth), you'll get a facebookId in the response.
	
   **Example request:** 
	```
	http://localhost:1337/auth/login?type=local&email='me@test.com'&password='secret'
	```
	
   **Example response:**
	```
	{
	    "auth": {
	        "email": "someemail@gmail.com",
	        //Note: The password has been removed from the JSON response because it should never really be available in plain text. Even when it is hashed.
	        "id": 1,
	        "createdAt": "2014-11-24T19:30:07.772Z",
	        "updatedAt": "2014-11-24T19:30:07.795Z"
	    },
	    "id": 1,
	    "createdAt": "2014-11-24T19:30:07.789Z",
	    "updatedAt": "2014-11-24T19:30:07.789Z"
	}
	```

2. If an account was created for the user, the user is automatically logged in.
3. Now, to gain the access token a.k.a JWT perform a GET request on `http://localhost:1337/user/jwt`.
        
	**Example response:**

	```
	{
	  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiIxfHVuZGVmaW5lZCIsInN1YiI6InNtYWxsIGFuZCBjdXJpb3VzIiwiYXVkIjoibWlubm93IiwiZXhwIjoxNDE3NDc0OTgwMTQzLCJuYmYiOjE0MTY4NzAxODAxNDQsImlhdCI6MTQxNjg3MDE4MDE0NCwianRpIjoiMDk0ZjBhMTAtNzQyZS0xMWU0LWFkYmMtMmY1ZWM4MmNhMzE0In0.LAq4n7SMjknE0umjQCwmMsmsyazjaueXP_QxIfC_p_0",
	  "expires": 1417474980143
	}
	```
	
4. This token can be used to perform later actions. You can use it via a Header, POST or GET request by passing it along like `access_token=MY_TOKEN`.
