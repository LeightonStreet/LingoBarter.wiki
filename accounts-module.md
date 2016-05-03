This page introduces `accounts` module.

## RESTFul Webservice

#### /accounts/authorize

* POST: User log in

```json
{
  "email": "zhangsan@email.com",
  "password": "password"
}
```
Response Syntax
```json
{
  "status": 200,
  "response": {
    "auth_token": "token string",
    "user_id": "user id",
    "username": "user name",
    "name": "display name",
    "complete": true
  }
}
```

#### /accounts/unauthorize

* GET: User log out

Response Syntax
```json
{
  "status": 200
}
```

#### /users

* POST: User sign up

```json
{
  "username": "user name",
  "email": "zhangsan@email.com",
  "password": "password"
}
```
Response Syntax
```json
{
  "status": 200,
  "response": {
    "email": "zhangsan@email.com"
  }
}
```

* PUT: Update user profile

```json
{
  "name": "display name",
  "tagline": "I am happy",
  "bio": "I am a student, blah",
  "teach_langs": [{
    "language_id": "EN",
    "level": 5
  },{
    "language_id": "FR",
    "level": 5
  }],
  "learn_langs": [{
    "language_id": "CN",
    "level": 2
  }],
  "location": {
    "type": "Point",
    "coordinates": [120.0, 90.4]
  },
  "birthday": datetime(),
  "gender": "male",
  "nationality": "China"
}
```
Response Syntax
```json
{
  "status": 200
}
```

* GET: User view own profile

Response Syntax
```json
{
  "status": 200,
  "response": {
    "name": "display name",
    "tagline": "I am happy",
    "bio": "I am a student, blah",
    "teach_langs": [{
      "language_id": "EN",
      "level": 5
    },{
      "language_id": "FR",
      "level": 5
    }],
    "learn_langs": [{
      "language_id": "CN",
      "level": 2
    }],
    "location": {
      "type": "Point",
      "coordinates": [120.0, 90.4]
    },
    "birthday": datetime(),
    "gender": "male",
    "nationality": "China"
  }
}
```

* DELETE: User delete account

Response Syntax
```json
{
  "status": 200
}
```

#### /users/\<user_id\>

* GET: User view other's profile

Response Syntax
```json
{
  "status": 200,
  "response": {
    "name": "display name",
    "tagline": "I am happy",
    "bio": "I am a student, blah",
    "teach_langs": [{
      "language_id": "EN",
      "level": 5
    },{
      "language_id": "FR",
      "level": 5
    }],
    "learn_langs": [{
      "language_id": "CN",
      "level": 2
    }],
    "location": {
      "type": "Point",
      "coordinates": [120.0, 90.4]
    },
    "birthday": datetime(),
    "gender": "male",
    "nationality": "China"
  }
}
```