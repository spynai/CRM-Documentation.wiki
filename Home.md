Fit Hub API is a gateway to seamlessly embed generative AI based hyper-customized wellness experience into your applications. This documentation will provide you with all the essential information you need to get started, from understanding the API endpoints, to making successful requests and handling responses. Below are the list of steps to get you onboarded quickly.

## Step 1: Set up your API key

We'll provide you with a unique api key and api secret. You'll need these credentials to authenticate your app users and embed Fit Hub experience within your app.

<b>Note:</b> Make sure to not share the credentials with anyone! The API key and secret should remain private.

## Step 2: Authenticate User Credentials

Before accessing the Fit Hub CRM API, it is necessary for your users to be authenticated. Send an authentication request to the following endpoint using the library of your choice or the terminal:

`https://us-central1-chat-6f260.cloudfunctions.net/generateToken`

This is a POST API that accepts 2 arguments in its body:

```javascript
{
    "apiKey": string, // provided credential
    "apiSecret": string, // provided credential
}
```

Example usage for the above API:

```console
curl --location 'https://us-central1-chat-6f260.cloudfunctions.net/generateToken' \
--header 'Content-Type: application/json' \
--data '{
  "apiKey": "",
  "apiSecret": ""
}'
```

The returned object from the endpoint is an authorization token that needs to be provided in all subsequent endpoint calls.

```javascript
{
    "token": string | null,
    "success": boolean,
    "status": number {
	200: "successful authentication",
	400: "missing credentials in query",
	410: "invalid credentials in query",
	500: "internal server error"
    },
    "error": string | null
}
```

Parse and retrieve the token from the response body. The received token is a Json Web Token (JWT) that'll be used to securely access all Fit Hub API endpoints. This token remains valid for 1 hour after which it needs to be generated again for each subsequent API access.

## Step 3: Create a client 

Before being able to run analysis on any client, it will be important to create a one time client record on Fit Hub's end for ease of access in subsequent API calls. Pass in the previously received token in the header. When onboarding a new client, send a request to the following endpoint:

`https://us-central1-chat-6f260.cloudfunctions.net/createClient`

The API accepts the following request body:

```javascript
{
  "clientId": string,
  "trainerId": string
}
```

In addition to the request body, The API requires the following request header:

```javascript
{
  x-forwarded-authorization: Bearer <AUTHORIZATION TOKEN>
}
```

Note: Don't Forget the keyword "**Bearer**" before putting down the token in **x-forwarded-authorization** Header.

Example usage for the above API:

```console
curl --location 'https://us-central1-chat-6f260.cloudfunctions.net/createClient' \
--header 'x-forwarded-authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjb21wYW55TmFtZSI6IkNPTVBBTllfUEZDIiwiaWF0IjoxNzEwMzU0ODA2LCJleHAiOjE3MTA5NTk2MDZ9.JQYTGaoRgyF_BIq3rea5h4d2hmuIGzo3CuYDggH_Xg' \
--header 'Content-Type: application/json' \
--data '{
    "clientId": "",
    "trainerId": ""
}'
```

The returned object from the endpoint contains the record Id (permanent until the client is deleted from our records) for the created client if the API call was a success. Please save the recordId on your end as it can be used to validate records when necessary. 

```javascript
{
    "recordId": string | null,
    "success": boolean,
    "status": number {
	200: "successful client creation",
	400: "missing client credentials",
        401: "token expired",
	410: "invalid credentials in query",
	500: "internal server error",
    },
    "error": string | null
}
```

## Step 4: Run Client Analysis

Finally run the client analysis to get necessary insights about the trainer-client interactions and feedback on how to improve your customer engagement.

`https://us-central1-chat-6f260.cloudfunctions.net//createAnalysis`

The API accepts the following request body:

```javascript
{
    "data": {
        "recordId?": string, // use either the recordId or {clientId, trainerId} pair to refer to the client record
        "clientId?": string,
        "trainerId?": string,
        "chatData": { // messaging data between trainer - client to be analyzed
            "messages": [
                {
                    "role": "trainer" | "client" | "system" | "assistant",
                    "body": string,
                    "created_at": ISOString,
                },
            ],
            "media_links": string[],
        },
        "dietPlan": { // assigned diet plan to the client
            "name": string,
            "description": string,
            "mealPlans": [
                {
                    "id": string,
                    "created_at": ISOString,
                    "modified_at": ISOString,
                    "name": string,
                    "description": string,
                    "preferred_time": ISOString,
                    "foods": [
                        {
                            "id": string,
                            "created_at": ISOString,
                            "modified_at": ISOString,
                            "quantity": number | string,
                            "food_ingredient": {
                                "id": string,
                                "created_at": ISOString,
                                "modified_at": ISOString,
                                "name": string,
                                "description": string,
                                "unit_of_measure": string,
                                "portion_size": string,
                                "calories": string,
                                "protein": string,
                                "fat": string,
                                "carbohydrates": string,
                                "is_private": boolean,
                                "is_allergen": boolean,
                                "photo": string,
                            },
                        },
                    ],
                },
            ],


        },
        "workoutPlan": { // assigned workout plan to the client
        },
    }
}
```

The returned object from the endpoint contains the data analysis.

```javascript
{
    "chatId": string,
    "sentiment": {
        "rating": "POSITIVE" | "NEGATIVE" | "NEUTRAL",
        "explanation": string,
    },
    "user_summary": {
         "activity": string,
         "nutrition": string,
     },
    "trainer_feedback": {
        "success": string,
        "improvements": string,
    },
    "success": boolean,
    "status": number {
	200: "successfully generated data analysis",
	500: "internal server error",
	510: "error generating data analysis"
    },
    "error": string | null
}
```

## Step 5: Submit Coach Feedback 

Use the following endpoint to submit analysis feedback from the coach,

`https://us-central1-chat-6f260.cloudfunctions.net/submitCoachFeedback`

The API accepts the following request body:

```javascript
{
  "rating": 0 | 1,
  "feedback": string,
  "chatId"?: string, // required
  "analysisId"?: string, // required
  "recordId?": string, // optional if clientId and trainerId are present
  "clientId?": string, // optional if recordId is present
  "trainerId?": string, // optional if recordId is present
}
```

Example usage for the above API:

```console
curl --location 'https://us-central1-chat-6f260.cloudfunctions.net/submitCoachFeedback' \
--header 'x-forwarded-authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjb21wYW55TmFtZSI6IkNPTVBBTllfUEZDIiwiaWF0IjoxNzEwMzU0ODA2LCJleHAiOjE3MTA5NTk2MDZ9.JQYTGaoRgyF_BIq3rea5h4d2hmuIGzo3CuYDggH_Xg' \
--header 'Content-Type: application/json' \
--data '{
    "chatId": "",
    "analysisId": "",
    "clientId": "",
    "trainerId": "",
    "rating": 1,
    "feedback": "This was really helpful. Thanks!"
}'
```

The returned object from the endpoint:

```javascript
{
    "success": boolean,
    "error": string | null,
    "message": string | null,
}
```