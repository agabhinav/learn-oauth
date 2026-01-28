# OAuth 2.0

### High-level reference
- [OktaDev: OAuth 2.0 and OpenID Connect (in plain English)](https://youtu.be/996OiexHze0?si=J3UluI4TqAQnetiH)

> **Scope note**
>
> This introduction focuses on foundational OAuth concepts.
> Some topics are intentionally omitted for now:
>
> - PKCE (Proof Key for Code Exchange)
> - Dynamic Client Registration
> - OAuth 2.1 updates

The OAuth 2.0 protocol framework defines a mechanism to allow a resource owner to delegate access to a protected resource for a client application, optionally limited by a set of scopes.

## 1. Delegated Authorization problem

*How can I let an application (client) access my data without giving it my password?*

Before OAuth, if an application or a website wanted to access *your* data such as your email contacts, then the app would ask you to provide *your username and password* so the app can login to your email (or other account) on your behalf and do whatever it needed to do. This was obviously not a good way to solve the problem.

With OAuth, you will see something like this:

![oauth-example-1](images/oauth-example-1.png)

|  |  |
| :--- | :--- |
| ![oauth-example-2](images/oauth-example-2.png) | When a user clicks on any of these links, the user is put into an *OAuth FLOW*.  |

## 2. OAuth 2.0 Flows

Reference: https://developer.okta.com/blog/2019/06/05/seven-ways-an-oauth-access-token-is-like-a-hotel-key-card

**Sample scenarios**
* Web application with server backend: authorization code flow
* Native mobile app: authorization code flow with PKCE
* JavaScript single-page app with API backend: implicit flow
* Microservices and APIs: client credentials flow

### 2.1 Authorization code (front channel + back channel)

![oauth-flow-authcode](images/oauth-flow-authcode.png)

**Scope and Consent**\
Access Token grants access to the client to do a *specific thing*.\
How does a client specify what thing it wants to do? E.g. client wants to read contacts but not delete contacts etc.

Authorization Server has a list of *scopes* that it understands. E.g. contacts.read, email.read etc. i.e. scopes is a list of permissions that the client could ask for. Authorization server uses this list of permissions to generate the *consent* screen that is presented to the user. User gives an explicit permission to allow or deny the access.
Access Token that is generated is limited or scoped to exactly the scopes that were requested in the beginning.

**Client Id and Secret**\
Every client that wants to use a particular authorization server has to do a one-time setup to get two things that will identify the client to the authorization server.
* Client Id
    * Passed along with the initial request on front channel.
    * Not sensitive.
* Client Secret
    * Used in the back channel for token exchange.
    * Sensitive info.

### 2.2 Implicit (front channel only)


> Note:
> The Implicit Flow is largely discouraged today due to security concerns
> (token exposure in the browser and URL fragments).\
> Modern SPAs should use Authorization Code Flow with PKCE instead.\
> PKCE (Proof Key for Code Exchange) protects authorization code flow
from interception attacks, especially for public clients like SPAs
and mobile apps.


![oauth-flow-implicit](images/oauth-flow-implicit.png)

### 2.3 Client Credentials (back channel only)

Reference: https://auth0.com/docs/flows/client-credentials-flow

With machine-to-machine (M2M) applications, such as CLIs, daemons, or services running on your back-end, the system authenticates and authorizes the app rather than a user. For this scenario, typical authentication schemes like username + password or social logins don't make sense. Instead, M2M apps use the Client Credentials Flow, in which they pass along their Client ID and Client Secret to authenticate themselves and get a token.

1. Client application authenticates with the Authorization Server using its Client ID and Client Secret (/oauth/token endpoint).
2. Authorization Server validates the Client ID and Client Secret.
3. Authorization Server responds with an Access Token.
4. Client application can use the Access Token to call an API on behalf of itself.
5. The API responds with requested data.

### 2.4	Resource owner password credentials (back channel only)


> Note:
> The Resource Owner Password Credentials (ROPC) flow is generally discouraged
> as it requires users to share their credentials directly with the client.
> It should only be used in highly trusted, legacy scenarios.


## 3. OAuth 2.0 and OpenID Connect

Reference: https://auth0.com/docs/tokens

OAuth was never designed for authentication.\
OAuth was designed for designed for permissions – whether a client has permissions to access your info. OAuth doesn’t care about who the user is.

![oidc](images/oidc.png)
* OpenID Connect is for **authentication**
    * Logging the user in
    * Making your accounts available in other systems
* OAuth 2.0 is for **authorization**
    * Granting access to your API
    * Getting access to user data in other systems

If an authorization server understands OpenID Connect, then you can ask for something called an **id token** in addition to the **access token**. This id token can be used by the client application to understand who the user is that just logged in. If the client application wants more info about the user, then it can use access token to call the `/userinfo` endpoint.

**id_tokens** are **JWTs (JSON Web Tokens)**, meaning they consist of a header, payload, and signature portion. You can use the header and signature to verify the authenticity of the token, while the payload contains the information about the user requested by your client.

**ID Tokens vs Access Tokens**\
***ID tokens*** are **JSON Web Tokens (JWT)** meant for use by the application only. Unlike an access token, the id token is designed for an application to understand a user’s identity.

For example, if there's an app that uses Google to log in users and to sync their calendars, Google sends an ID token to the app that includes information about the user. The app then parses the token's contents and uses the information (including details like name and profile picture) to customize the user experience.

This token authenticates the user to the application. The audience (the `aud` claim) of the token is set to the application's identifier, which means that only this specific application should consume this token.

OpenID Connect provides a stable user identifier, standardized set of scopes and claims for user identity.

**Sample screenshot of a decoded id_token**\
![id-token](images/id-token.png)

**Payload** contains the user info and can be decoded by the client.\
**Signature** can be used to verify that the id token hasn’t been modified or compromised or changed in any way in flight.

***Access tokens*** (which aren't always JWTs) are used to inform an API that the bearer of the token has been authorized to access the API and perform a predetermined set of actions (specified by the `scopes` granted).\
Access tokens are meant for **resource servers**, not for client applications
to parse or rely on user identity claims.

![oidc-authcode-flow](images/oidc-authcode-flow.png)

## 4. Token Validation

### 4.1 By Signature


OAuth2 authorization servers typically sign JWT access tokens using
asymmetric cryptography and publish public signing keys via JWKS (JSON Web Key Set).

Resource server can utilize auth server’s public keys to validate the token.

### 4.2 Introspection

References:
- https://tools.ietf.org/html/rfc7662
- https://www.oauth.com/oauth2-servers/token-introspection-endpoint/

![token-introspection](images/token-introspection.png)

When an OAuth 2.0 client makes a request to the resource server, the resource server needs some way to verify the access token. This verification requires coordination between the resource and authorization servers.

**Introspection Endpoint** is an OAuth 2.0 endpoint that takes a parameter representing an OAuth 2.0 token and returns a JSON document representing the meta information surrounding the token, including whether this token is currently active.

**Introspection Request** is a POST request containing a parameter named `token`. To prevent token scanning attacks, the introspection endpoint requires some form of authorization to access this endpoint, such as client authentication (id + secret) or a separate OAuth 2.0 access token such as the bearer token.

*Example requests*\
Example-1: A protected resource calls a token introspection endpoint to query about an OAuth 2.0 bearer token. The protected resource is using a separate OAuth 2.0 bearer token to authorize this call.

```
POST /introspect HTTP/1.1
Host: auth-server.com
Accept: application/json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer 23410913-abewfq.123483

token=2YotnFZFEjr1zCsicMWpAA
```

Example-2: The protected resource uses a client identifier and client secret to authenticate itself to the introspection endpoint.

```
POST /introspect HTTP/1.1
Host: server.example.com
Accept: application/json
Content-Type: application/x-www-form-urlencoded
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW

token=mF_9.B5f-4.1JqM&token_type_hint=access_token
```

**Introspection Response**\
Authorization server responds with a JSON object with the properties listed below.

| name | required / optional | info |
| --- | --- | --- |
| active | REQUIRED | Boolean indicator of whether or not the presented token is currently active. “true” value indicates that a given token has been issued by the auth server, has not been revoked by the resource owner, and has not expired. |
| scope | OPTIONAL | A JSON string containing a space-separated list of scopes associated with this token. |
| client_id | OPTIONAL | Client identifier for the OAuth 2.0 client that requested this token. |
| username | OPTIONAL | Human-readable identifier for the resource owner who authorized this token. |
| token_type | OPTIONAL | Type of the token. |
| exp | OPTIONAL | Integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token will expire. |
| iat | OPTIONAL | When the token was originally issued. |
| sub | OPTIONAL | Subject of the token. Usually a machine-readable identifier of the resource owner who authorized this token. |
| aud | OPTIONAL | Service-specific string identifier or list of string identifiers representing the intended audience for this token. |
| iss | OPTIONAL | String representation of the issuer of this token. |

*Example responses*
```
HTTP/1.1 200 OK
Content-Type: application/json

{
 "active": true,
 "client_id": "l238j323ds-23ij4",
 "username": "jdoe",
 "scope": "read write dolphin",
 "sub": "Z5O3upPC88QrAjx00dis",
 "aud": "https://fhir-server/resource",
 "iss": "https://auth-server.com/",
 "exp": 1419356238,
 "iat": 1419350238,
 "extension_field": "twenty-seven"
}

HTTP/1.1 200 OK
Content-Type: application/json

{
 "active": false
}

HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8
 
{
  "error": "invalid_client",
  "error_description": "The client authentication was invalid"
} 
```

Below image shows token introspection example in Postman.\
![token-introspection-postman](images/token-introspection-postman.png)
