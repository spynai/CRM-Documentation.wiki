Fit Hub API is a gateway to seamlessly embed generative AI based hyper-customized wellness experience into your applications. This documentation will provide you with all the essential information you need to get started, from understanding the API endpoints, to making successful requests and handling responses. Below are the list of steps to get you onboarded quickly.

## Step 1: Set up your API key

We'll provide you with a unique api key and api secret. You'll need these credentials to authenticate your app users and embed Fit Hub experience within your app.

<b>Note:</b> Make sure to not share the credentials with anyone! The API key and secret should remain private.

## Step 2: Authenticate User Credentials

Before accessing the Fit Hub app api, it is necessary for your app users to be authenticated. Send an authentication request to the following endpoint using the library of your choice or the terminal:

`https://us-central1-chat-6f260.cloudfunctions.net/corporateApiAuthentication`

This is a POST API that accepts 4 arguments in its body (and 2 optional fields):

```javascript
{
    "name": string, // user name
    "email": string, // unique user email
    "api_key": string, // provided credential
    "api_secret": string, // provided credential
    "sub_organization_id": string, // (optional) corporate/organization id of the user  
    "sub_organization_name": string, // (optional) corporate/organization name of the user  
}
```

Example usage for the above API:

`curl -H 'Content-Type: application/json' -X POST -d '{"data": { "name": "", "email": "", "api_key": "", "api_secret": "" }}' 'https://us-central1-chat-6f260.cloudfunctions.net/corporateApiAuthentication'`

The returned object from the endpoint is a json blob with the following data structure:

```javascript
{
    "token": string | null,
    "success": boolean,
    "status": number {
	200: "successfully signed in user",
	400: "missing credentials in query",
	410: "invalid credentials in query",
	500: "internal server error",
	510: "error creating user account in fit hub"
    },
    "error": string | null
}
```

Parse and retrieve the token from the response body. The received token is a Json Web Token (JWT) that'll be used to securely access all Fit Hub API endpoints. This token remains valid for 1 hour after which it needs to be generated again for each subsequent API access.

## Step 3: Access the Fit Hub experience

After authenticating user credentials and receiving the token, Fit Hub app experience can be accessed from within your app using the endpoint:

`https://chat-6f260.web.app/corporation?token=<received token from authentication api>`

You can integrate the endpoint as an iframe, webview or redirect your users to the web.

