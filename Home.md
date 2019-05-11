![image](https://user-images.githubusercontent.com/10678997/57565876-01281b00-73f8-11e9-8d86-911faa4a6c0f.png)
This example comes with a complete REST API to handle Authentication and CRUD features on Users and their corresponding Profile. You may view the complete access points in this document.

## Routes

- [Auth](#auth)

  - [Get Authenticated User](#1-get-authenticated-user)
  - [Login User](#2-login-user)

- [Profile](#profile)

  - [Get Current Profile](#1-get-current-profile)
  - [Create Update Profile](#2-create-update-profile)
  - [Get All Profiles](#3-get-all-profiles)
  - [Get User's Profile](#4-get-users-profile)
  - [Delete Profile](#5-delete-profile)

- [Users](#users)

  - [Register User](#1-register-user)

- [Default](#default)

  - [Test API](#1-test-api)

---

## Auth

### 1. Get Authenticated User

Get authenticated user given the token, must provide `x-auth-token` with the `token` generated on successful registration and login.

**_Endpoint:_**

```bash
Method: GET
Type: RAW
URL: http://localhost:5000/api/auth
```

**_Headers:_**

| Key          | Value     | Description           |
| ------------ | --------- | --------------------- |
| x-auth-token | {{token}} | Provide valid `token` |

**_Responses:_**

Status: Success Response | Code: 200

```js
{
  "_id": "5cd6831f1acb4f0b691c4ef6",
  "email": "hello@email.com",
  "avatar": "//www.gravatar.com/avatar/cb440f309ad5be39a03b7e7c0ba9d4d6?s=200&r=pg&d=mm",
  "date": "2019-05-11T08:09:03.479Z",
  "__v": 0
}
```


Status: Validation Error | Code: 401

```js
{
  "msg": "Token is not valid"
}
```

### 2. Login User

Login user with email and password, returns a token on successful login.

**_Endpoint:_**

```bash
Method: POST
Type: RAW
URL: http://localhost:5000/api/auth
```

**_Headers:_**

| Key          | Value            | Description                               |
| ------------ | ---------------- | ----------------------------------------- |
| Content-Type | application/json | `content-type` must be `application/json` |

**_Body:_**

```js
{
  "email": "hello@email.com",
  "password": "password"
}
```

**_Responses:_**

Status: Success Response | Code: 200

```js
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1Y2Q2ODMxZjFhY2I0ZjBiNjkxYzRlZjYiLCJpYXQiOjE1NTc1NzExOTEsImV4cCI6MTU1NzkzMTE5MX0.678z6gMvFPLkqjepxahfb_NochizvZbu5neaqUL5LvE"
}
```


Status: Validation Error | Code: 400

```js
{
  "errors": [
    {
      "location": "body",
      "param": "email",
      "msg": "Please include a valid email"
    },
    {
      "location": "body",
      "param": "password",
      "msg": "Password is required"
    }
  ]
}
```

## Profile

### 1. Get Current Profile

Get authenticated user's profile given the token, must provide `x-auth-token` with the `token` generated on successful registration and login.

**_Endpoint:_**

```bash
Method: GET
Type: RAW
URL: http://localhost:5000/api/profile/me
```

**_Headers:_**

| Key          | Value     | Description           |
| ------------ | --------- | --------------------- |
| x-auth-token | {{token}} | Provide valid `token` |

**_Responses:_**

Status: Success Response | Code: 200

```js
{
  "_id": "5cd6834d1acb4f0b691c4ef7",
  "user": {
    "_id": "5cd6831f1acb4f0b691c4ef6",
    "email": "hello@email.com",
    "avatar": "//www.gravatar.com/avatar/cb440f309ad5be39a03b7e7c0ba9d4d6?s=200&r=pg&d=mm"
  },
  "firstName": "John",
  "lastName": "Doe",
  "username": "john.doe",
  "date": "2019-05-11T08:09:49.181Z",
  "__v": 0
}
```


Status: Validation Error | Code: 401

```js
{
  "msg": "Token is not valid"
}
```

### 2. Create Update Profile

Create or update the user's profile, must provide `x-auth-token` with the `token` generated on successful registration and login.

**_Endpoint:_**

```bash
Method: POST
Type: RAW
URL: http://localhost:5000/api/profile
```

**_Headers:_**

| Key          | Value     | Description           |
| ------------ | --------- | --------------------- |
| x-auth-token | {{token}} | Provide valid `token` |
| Content-Type | application/json | `content-type` must be `application/json` |

**_Body:_**

```js
{
  "firstName": "John", 
  "lastName": "Doe", 
  "username": "john.doe"
}
```

**_Responses:_**

Status: Success Response | Code: 200

```js
{
  "_id": "5cd6834d1acb4f0b691c4ef7",
  "user": "5cd6831f1acb4f0b691c4ef6",
  "firstName": "John",
  "lastName": "Doe",
  "username": "john.doe",
  "date": "2019-05-11T08:09:49.181Z",
  "__v": 0
}
```

Status: Validation Error | Code: 400

```js

{
  "errors": [
    {
      "location": "body",
      "param": "firstName",
      "msg": "First Name is required"
    },
    {
      "location": "body",
      "param": "lastName",
      "msg": "Last Name is required"
    },
    {
      "location": "body",
      "param": "username",
      "msg": "Username is required"
    }
  ]
}
```

Status: Validation Error | Code: 401

```js
{
  "msg": "Token is not valid"
}
```

### 3. Get All Profiles

Get all profiles.

**_Endpoint:_**

```bash
Method: GET
Type: RAW
URL: http://localhost:5000/api/profile
```

**_Responses:_**

Status: Success Response | Code: 200

```js
[
  {
    "_id": "5cd6476507e48607c355df5b",
    "user": {
      "_id": "5cd6474c07e48607c355df5a",
      "email": "paulcham91@gmail.com",
      "avatar": "//www.gravatar.com/avatar/3e81e650b21be1b3ce771dce1c0c9653?s=200&r=pg&d=mm"
    },
    "firstName": "Paul",
    "lastName": "Cham",
    "username": "pol.cham",
    "date": "2019-05-11T03:54:13.600Z",
    "__v": 0
  },
  {
    "_id": "5cd6834d1acb4f0b691c4ef7",
    "user": {
      "_id": "5cd6831f1acb4f0b691c4ef6",
      "email": "hello@email.com",
      "avatar": "//www.gravatar.com/avatar/cb440f309ad5be39a03b7e7c0ba9d4d6?s=200&r=pg&d=mm"
    },
    "firstName": "John",
    "lastName": "Doe",
    "username": "john.doe",
    "date": "2019-05-11T08:09:49.181Z",
    "__v": 0
  }
]
```

### 4. Get User's Profile

Get user's profile by their userId.

**_Endpoint:_**

```bash
Method: GET
Type: RAW
URL: http://localhost:5000/api/profile/user/{{userId}}
```

**_Parameters:_**

| Key | Value | Description |
| --- | ------|-------------|
| userId | 5cd6831f1acb4f0b691c4ef6 | userId must be a valid user._id |

**_Responses:_**

Status: Success Response | Code: 200

```js
{
  "_id": "5cd6834d1acb4f0b691c4ef7",
  "user": {
    "_id": "5cd6831f1acb4f0b691c4ef6",
    "email": "hello@email.com",
    "avatar": "//www.gravatar.com/avatar/cb440f309ad5be39a03b7e7c0ba9d4d6?s=200&r=pg&d=mm"
  },
  "firstName": "John",
  "lastName": "Doe",
  "username": "john.doe",
  "date": "2019-05-11T08:09:49.181Z",
  "__v": 0
}
```

Status: Validation Error | Code: 400

```js
{
  "msg": "Profile not found"
}
```

### 5. Delete Profile

Delete current user and their corresponding profile, must provide `x-auth-token` with the `token` generated on successful registration and login.

**_Endpoint:_**

```bash
Method: DELETE
Type: RAW
URL: http://localhost:5000/api/profile
```

**_Headers:_**

| Key          | Value     | Description           |
| ------------ | --------- | --------------------- |
| x-auth-token | {{token}} | Provide valid `token` |

**_Responses:_**

Status: Success Response | Code: 200

```js
{ 
  "msg": "User removed"
}
```

## Users

### 1. Register User

Register user given their email and password, returns the token upon successful registration.

**_Endpoint:_**

```bash
Method: POST
Type: RAW
URL: http://localhost:5000/api/users
```

**_Headers:_**

| Key          | Value     | Description           |
| ------------ | --------- | --------------------- |
| Content-Type | application/json | `content-type` must be `application/json` |

**_Body:_**

```js
{
  "email": "hello@email.com",
  "password": "password"
}
```

**_Responses:_**

Status: Success Response | Code: 200

```js
{ 
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1Y2Q2ODMxZjFhY2I0ZjBiNjkxYzRlZjYiLCJpYXQiOjE1NTc1NjIxNDMsImV4cCI6MTU1NzkyMjE0M30.BP7n27AVY9MKTz1ViHMJWOVqQGMktJmT8AJWrZuQoP0"
}
```

Status: Validation Error | Code: 400

```js
{
  "msg": "User already exists"
}
```

## Default

### 1. Test API

Test if the Base API is running.

**_Endpoint:_**

```bash
Method: GET
Type: RAW
URL: http://localhost:5000/
```

Status: Success Response | Code: 200

```js
API Running
```