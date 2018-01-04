# Introduction
OAuth2 is an authorization framework that allows an application to fetch information about the user from third party resources like Google, Facebook etc. The application need not know the credential details(username, password) of the user, still it will be able to fetch information using tokens that are generated dynamically.

When it comes to Google, we can fetch user details, drive information and many many more data using OAuth2.

# Working 
For almost all the Resource Applications (Google, Facebook, Twitter, Linkedin etc), the process of implementing OAuth2 is the same. In brief, the OAuth2 works as follows:

1. We start by showing the user a '**consent page**' where the user enters the username and password. The page url has client_id attached to the url.
2. The Resource Application now gives us '**Authorization Token**' as response in the URL.
3. We use this 'Authorization Token', client_id, client_secret to get '**Access Token**'.
4. We save this 'Access Token' and use it anytime to fetch information about the user.

# Detail Implementation
Lets understand the implementation in detail without using any framework. For example purpose, lets consider a Resource Application as Google.

### Application Registration
The first step to implement OAuth2 is to register our application with the Resource Application that we want to use. We normally need to give an **Application Name**, **Application URL** and **Redirect/Callback URL**. The Redirect URL is the end point of our application where the Resource Application will redirect to handle Authorization or Access Tokens.

For Google, we can create application [here](https://console.developers.google.com/apis/dashboard)
Once the application is registered successfully, we will be provided with Client id and Client secret.
* **Client Id**: is an identifier to identify our application which is publicly exposed.
* **Client Secret**: is used to authenticate the identity of an application.

### Oauth2 Implementation
Once we have our application registered, we will have to implement OAuth2 as follows:
1. **Implementing Consent Page**: We need to hit the Consent Page of the Resource Application. The Consent Page end point is normally exposed to us by the Resource Application. Its a GET request and is of the following format:

https://RESOUECE_END_POINT?response_type=code&client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=SCOPE

The **response_type** has a value **code** which indicates a **grant type**. There are different grant types but **Authorization Code** is the most commonly used.

The redirect uri is the endpoint in our application which will handle the response of the above request.

**SCOPE** specifies what we want to access. In the below example, we want to access email. Likewise, there are many other scopes listed [here](https://developers.google.com/identity/protocols/googlescopes) for google. It should be noted that we need to give those scope which we want to access using Access Token later. Giving one scope and trying to accessing other information will lead to “insufficientPermissions” error.

Eg.
https://accounts.google.com/o/oauth2/v2/auth?response_type=code&client_id=1066817426142-41pk11rn01ed3tnaofsriq74pkfciqdc.apps.googleusercontent.com&redirect_uri=http://localhost:3000/oauth2callback&scope=https://www.googleapis.com/auth/userinfo.email

2. **Fetching Authorization Code**: The Resource Application will now provide us an Authorization Code in the redirect url that we have provided. The Code is temporary and short lived.
Eg: http://localhost:3000/oauth2callback?code=4/KC-KMQQkAqDpJV65hmZQb8GFNDNU8VgYlUx_VZhUXCI#

3. **Fetching Access Token**: We know use this Authorization Code, CLIENT ID, CLIENT SECRET to get ACCESS TOKEN by using POST call.
>     var data = {
>         code : authorizationCode,
>         client_id : CLIENT_ID,
>         client_secret : CLIENT_SECRET,
>         redirect_uri : REDIRECT_URI,
>         grant_type: 'authorization_code'
>     };

>     var options = {
>         url : ACCESS_KEY_END_POINT,
>         method : 'POST',
>         form : data
>     }

>     request.post(options, function(err, res, body) {
>         if(!err) {
>             accessInfo = JSON.parse(body);
>             request.get({url:"https://www.googleapis.com/oauth2/v1/userinfo?alt=json&access_token="+accessInfo.access_token}, function (err, res, body) {
>                 console.log(body)
>             })
>         }
>     })

We can save the Access Token.

4. **Fetching User Details**: We can use this Access Token to fetch user information anytime by simply making some get calls.
https://www.googleapis.com/oauth2/v1/userinfo?alt=json&access_token="+accessInfo.access_token

# Bibliography
[Digital Ocean](https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2)
[Google Scopes](https://developers.google.com/identity/protocols/googlescopes)
