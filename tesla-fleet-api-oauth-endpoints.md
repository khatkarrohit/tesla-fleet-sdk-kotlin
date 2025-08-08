# Tesla Fleet API - OAuth Endpoints Documentation

## Overview
This document provides information about the OAuth endpoints in the Tesla Fleet API. These endpoints allow you to authenticate with the Tesla API and manage access tokens.

Official documentation: https://developer.tesla.com/docs/fleet-api#authentication

## Base URL
The base URL for the Tesla OAuth API:
- `https://auth.tesla.com`

## Authentication Flow

The Tesla Fleet API uses the OAuth 2.0 authorization code flow with PKCE (Proof Key for Code Exchange) for authentication. The flow consists of the following steps:

1. Generate a code verifier and code challenge
2. Redirect the user to the Tesla authorization page
3. Receive an authorization code
4. Exchange the authorization code for an access token
5. Use the access token to make API requests
6. Refresh the access token when it expires

## Endpoints

### Authorize
Redirects the user to the Tesla authorization page.

**Endpoint:** `GET /oauth2/v3/authorize`

**Query Parameters:**
- `client_id` (string, required): The client ID for your application
- `code_challenge` (string, required): The PKCE code challenge
- `code_challenge_method` (string, required): The method used to generate the code challenge (S256)
- `redirect_uri` (string, required): The URI to redirect to after authorization
- `response_type` (string, required): Must be "code"
- `scope` (string, required): Space-separated list of scopes
- `state` (string, optional): A value that will be returned in the redirect

**Response:**
Redirects to the specified `redirect_uri` with an authorization code.

### Token
Exchanges an authorization code for an access token.

**Endpoint:** `POST /oauth2/v3/token`

**Request Body:**
```json
{
  "grant_type": "authorization_code",
  "client_id": "string",
  "code": "string",
  "code_verifier": "string",
  "redirect_uri": "string"
}
```

**Response:**
```json
{
  "access_token": "string",
  "token_type": "Bearer",
  "expires_in": 0,
  "refresh_token": "string",
  "id_token": "string",
  "state": "string"
}
```

### Refresh Token
Refreshes an expired access token.

**Endpoint:** `POST /oauth2/v3/token`

**Request Body:**
```json
{
  "grant_type": "refresh_token",
  "client_id": "string",
  "refresh_token": "string"
}
```

**Response:**
```json
{
  "access_token": "string",
  "token_type": "Bearer",
  "expires_in": 0,
  "refresh_token": "string",
  "id_token": "string",
  "state": "string"
}
```

### Revoke Token
Revokes an access token or refresh token.

**Endpoint:** `POST /oauth2/v3/revoke`

**Request Body:**
```json
{
  "token": "string",
  "client_id": "string"
}
```

**Response:**
Returns a 200 OK status code if successful.

## Data Models

### TokenResponse
Response for token and refresh token requests.

```json
{
  "access_token": "string",
  "token_type": "Bearer",
  "expires_in": 0,
  "refresh_token": "string",
  "id_token": "string",
  "state": "string"
}
```

## Scopes

The Tesla Fleet API supports the following scopes:

- `openid`: Required for OpenID Connect
- `email`: Access to the user's email address
- `offline_access`: Ability to use refresh tokens
- `user_data`: Access to user data
- `vehicle_device_data`: Access to vehicle data
- `vehicle_cmds`: Ability to send commands to vehicles
- `vehicle_charging_cmds`: Ability to send charging commands to vehicles
- `energy_device_data`: Access to energy device data
- `energy_cmds`: Ability to send commands to energy devices

## Security Considerations

1. **Token Storage**: Store access tokens and refresh tokens securely.
2. **HTTPS**: Always use HTTPS for all API requests.
3. **Token Expiration**: Access tokens expire after a certain period (typically 8 hours). Use the refresh token to obtain a new access token.
4. **Scope Limitation**: Request only the scopes your application needs.
5. **PKCE**: Always use PKCE to prevent authorization code interception attacks.

## Implementation Notes

1. The code verifier should be a random string of between 43 and 128 characters.
2. The code challenge is the base64url-encoded SHA-256 hash of the code verifier.
3. Access tokens are valid for a limited time (specified in the `expires_in` field of the token response).
4. Refresh tokens can be used to obtain new access tokens without requiring the user to re-authenticate.
5. The `id_token` is a JWT containing claims about the authentication of the user.