Grasshopper supports OAuth 2.0 for external system integration. The following is a guide on how the REST APIs can be used to obtain and use an OAuth Access Token.

For a simple guide on what an OAuth workflow looks like, please follow the "Web Server Apps" workflow description on [Aaron Parecki's Blog](https://aaronparecki.com/articles/2012/07/29/1/oauth2-simplified#web-server-apps).

First, **Clients**. An OAuth **Client** is an entity that is created ahead of time on the Grasshopper server. A Client represents an external trusted service that wishes to invoke requests on Grasshopper on behalf of a user. A Client will request access from the user to perform these actions (this is the "grant" step). A Client's authenticity is verified by a "secret" that is generated at the time that the Client is created. Only the Client and the Grasshopper server should know this secret.

These instructions are written in terms of requests that need to be made against the Grasshopper REST API in order for an administrator of an application to create an access token that can be used to perform requests on behalf of another user.

### 1. Create a client

In order to grant an access token, you must grant it to a Client. If the Client you intend to use already exists, skip to step #2.

A client can be created by issuing a POST request to `/api/auth/oauth/client` with body: `displayName=<display name>&redirectUri=<redirect uri>` as an administrator user.

The display name is the name that will be shown for the client in any UI's. The redirect URI will be discussed in the next step. The response of the request will contain the client, including the client's ID and secret that was generated for it. The ID and secret together are considered the **client credentials**.

### 2. Grant an Authorization Code

Now that you have a Client that has an ID and a secret, the next step is to grant an authorization code. An authorization code is a temporary key that indicates a user's intent to allow a client to have an access token. This is **NOT** an access token. In Grasshopper, the authorization code expires in 15 minutes.

To grant an authorization code for a user, you must have an administrator session. Then you can invoke the following POST request to: `/api/auth/oauth/grant` with body: `response_type=code&client_id=<client id>&for_user_id=<user id>&redirect=false`

Note that `response_type` must be provided, and the only supported value is currently `code`. The `client_id` is the ID of the client who is being granted the authorization code. The parameter `for_user_id` is custom to Grasshopper and is not a standard OAuth 2.0 field. It indicates the user on whose behalf the administrator is granting the authorization code. Note that if `for_user_id` is omitted, then standard OAuth 2.0 functionality takes place which is to grant an authorization code for the current user session.

The `redirect=false` parameter impacts the response method. If `true` (or unspecified), the request will redirect to the Client's configured "Redirect URI" with the authorization code set to a `code` query string parameter. This is how the authorization code is transmitted to the Client in OAuth 2.0. If `redirect=false`, then we will instead send the response body in the form of: `{'redirectUri': 'http://www.myclient.com/redirect?code=<authorization code>'}` -- in which case the granted authorization code can be extracted from the query string parameter.

Once this authorization code is obtained, a client can **exchange** it for an access token within 15 minutes.

### 3. Exchange for an Access Token

Now that we have an authorization code, it can be exchanged for an access token by the Client. The request to exchange for an access token does not need a user session, instead the **client credentials** are used for authentication (Client ID and secret). To exchange for an access token, perform a POST request to `/api/auth/oauth/exchange` with body: `grant_type=authorization_code&code=<authorization code>&redirect_uri=<client redirect uri>&client_id=<client id>&client_secret=<client secret>`.

The `grant_type` parameter must be `authorization_code` as that is all Grasshopper currently supports. The `code` parameter is the authorization code that was granted in Step #2. The `redirect_uri` **MUST** match the client's configured Redirect URI. The `client_id` and `client_secret` are the **client credentials** that authenticate the request.

**Make sure you are doing this request on the application the client is created for and NOT on the global admin**

The response of this request will be of the form:

`{'access_token': '<access token>'}`

Note that the access token **does not expire**, however it can be deleted in order to revoke access by sending a DELETE request to: `/api/auth/oauth/accessToken/token` with body: `token=<token>`.

Now that we have an access token, we can use it to perform requests on half of the user.

### 4. Using an Access Token

To use the access token, simply add the following header to requests that your Client makes:

`Authorization: Bearer <token>`

For example:

Getting your own user information:
```bash
curl -H "Authorization: Bearer PSzrQ0ZveUImF....H06x1jCXprnGvDfTBWUM" https://2015-16.timetable.cam.ac.uk/api/me | python -mjson.tool
```

Getting all the parts in the system:
```bash
curl -H "Authorization: Bearer PSzrQ0ZveUImF....H06x1jCXprnGvDfTBWUM" "https://2015-16.timetable.cam.ac.uk/api/orgUnit?type=part" | python -mjson.tool
```

Getting all the parts in the system but add whether you can manage them:
```bash
curl -H "Authorization: Bearer PSzrQ0ZveUImF....H06x1jCXprnGvDfTBWUM" "https://2015-16.timetable.cam.ac.uk/api/orgUnit?type=part&includePermissions=true" | python -mjson.tool
```