# API
The CloudLink Omega API utilizes simple REST requests that are either `application/json` or `text/plain` requests/responses.

The public CLΩ API server is available at `https://omega.mikedev101.cc/api/v0`.

# Creating an account
## Request
### URL
`POST /api/v0/register`

### Body
Use `application/json`.
```js
{
    "username": string,
    "password": string,
    "email": string,
}
```

### Requirements
* Username must be at least 3 characters long, and no longer than 20.
* Password must be at least 8 characters long, and no longer than 128.
* A valid email address must be provided.

## Response
### Successful
#### Code
`201 Created`

#### Output body
```
OK
```

### Validation failure
#### Code
`400 Bad Request`

#### Example body
```
Validation failed:
username: required
password: required
email: required
```

# Logging in / getting a session token
## Request
### URL
`POST /api/v0/login`

### Body
Use `application/json`.
```js
{
    "email": string,
    "password": string,
}
```

### Requirements
* A valid email address must be provided.
* Password must be at least 8 characters long, and no longer than 128.

## Response
### Successful
#### Code
`200 OK`

#### Output body
```
(A ULID string will be generated here - This will be your session token. Expires after 24 hours)
```

### Validation failure
#### Code
`400 Bad Request`

#### Example body
```
Validation failed:
email: required
password: required
```