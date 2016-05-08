This page introduces `accounts` module.

## RESTFul Webservice

### Basic Logic

Some endpoints need user to be log-in in order to have access. Below is client-side sample code I write with python module `requests`. Hope it can be helpful. 

```python
import requests
import json

url_base = "http://localhost:8080/api/v1"

headers = {'content-type': 'application/json'}
payload = {
    'email': "jet.in.brain@gmail.com",
    'password': "911119"
}
res = requests.post(url_base + "/accounts/authorize", data=json.dumps(payload), headers=headers)
if res['status'] == 200:
    auth = res['response']['auth_token']
    headers = {}
    if auth:
        headers['Authentication-Token'] = auth
    files = {'image': ('imgres.jpg', open('/home/lihe/Desktop/6743894.jpg', 'rb'), 'image/jpg', {'Expires': '0'})}
    r = requests.put(url_base + '/users/upload', files=files, headers=headers)
    print r.text
```

### /accounts/authorize

* POST: User log in

> Request Syntax
```json
{
  "email": "zhangsan@email.com",
  "password": "password"
}
```
Response Syntax
```json
{
    "message": "Successfully log in", 
    "response": {
        "auth_token": "Cg8i0A.73uQW6OnrckCNZv_qOuU34kngdM", 
        "complete": false, 
        "name": null, 
        "user_id": "572d909f1d41c80c5bec35f5", 
        "username": "doomdagger"
    }, 
    "status": 200
}
{
    "message": {
        "email": "Please confirm your email address"
    }, 
    "status": 403
}
{
    "message": {
        "password": "Invalid password"
    }, 
    "status": 406
}
{
    "message": {
        "email": "User does not exist"
    }, 
    "status": 404
}
```

### /accounts/unauthorize

* GET: User log out (***Need `Authentication-Token` in headers***)

>Response Syntax
```json
{
    "message": "Successfully log out", 
    "status": 200
}
```

### /accounts/password

* PUT: User update password (***Need `Authentication-Token` in headers***)

> Request Syntax
```json
{
  "cur_password": "123456",
  "new_password": "432155"
}
```
Response Syntax
```json
{
    "message": "Successfully change password", 
    "status": 200
}
{
    "message": {
        "cur_password": "Invalid password"
    }, 
    "status": 406
}
```

### /accounts/password/reset

* POST: User request password reset instruction

> Request Syntax
```json
{
  "email": "jet.in.brain@gmail.com"
}
```
Response Syntax
```json
{
    "message": "Successfully send password reset instruction", 
    "status": 200
}
{
    "message": {
        "email": "User does not exist"
    }, 
    "status": 404
}
```

### /accounts/username

* PUT: User update username (***Need `Authentication-Token` in headers***)

> Request Syntax
```json
{
  "username": "user name"
}
```
Response Syntax
```json
{
    "message": "Successfully change username", 
    "status": 200
}
{
    "message": {
        "username": "Unchanged username"
    }, 
    "status": 304
}
{
    "message": {
        "username": "Username has been taken"
    }, 
    "status": 409
}
```

### /accounts/confirm

* POST: User request confirmation instruction

> Request Syntax
```json
{
  "email": "jet.in.brain@gmail.com"
}
```
Response Syntax
```json
{
    "message": "Successfully send confirmation instruction", 
    "status": 200
}
{
    "message": {
        "email": "User does not exist"
    }, 
    "status": 404
}
```

### /users

* POST: User sign up

> Request Syntax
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
    "message": "User has been created. You need to confirm the email to log in", 
    "response": {
        "email": "jet.in.brain@gmail.com"
    }, 
    "status": 200
}
{
    "message": {
        "email": "Email address has been taken", 
        "username": "Username has been taken"
    }, 
    "status": 409
}
```

* PUT: Update user profile (***Need `Authentication-Token` in headers***)

> Request Syntax
```json
{
  "bio": "new bio",
  "teach_langs": [
    {
      "language_id": "Cantonese",
      "level": 4
    },
    {
      "language_id": "Korean",
      "level": 5
    },
    {
      "language_id": "Spanish",
      "level": 4
    }
  ],
  "settings": {
    "strict_lang_match": true,
    "hide_from_search": false,
    "same_gender": false,
    "age_range": [
      2,
      4
    ]
  },
  "gender": "female",
  "birthday": 1340942400.0,
  "nationality": "China",
  "learn_langs": [
    {
      "language_id": "English",
      "level": 1
    },
    {
      "language_id": "French",
      "level": 2
    }
  ]
}
```
Response Syntax
```json
{
    "message": "Successfully updated user profile", 
    "status": 200
}
```

* GET: User view own profile (***Need `Authentication-Token` in headers***)

>Response Syntax
```json
{
    "message": "Successfully get user own profile", 
    "response": {
        "response": {
            "id": "572e6d091d41c858e69c86fd",
            "avatar_url": null, 
            "bio": null, 
            "birthday": null, 
            "email": "jet.in.brain@gmail.com", 
            "gender": "unknown", 
            "learn_langs": [], 
            "learn_points": {
                "corrections": 0, 
                "favorites": 0, 
                "pronunciations": 0, 
                "transcriptions": 0, 
                "translations": 0, 
                "transliterations": 0
            }, 
            "location": null, 
            "name": "doomdagger", 
            "nationality": null, 
            "settings": {
                "age_range": [
                    14, 
                    90
                ], 
                "hide_from_nearby": false, 
                "hide_from_search": false, 
                "hide_info_fields": ["location", "nationality", "birthday", "current_login_at", "gender"], 
                "partner_confirmation": true,
                "same_gender": false, 
                "strict_lang_match": false
            }, 
            "tagline": null, 
            "teach_langs": [], 
            "username": "doomdagger"
        }
    }, 
    "status": 200
}
```

* DELETE: User delete account (***Need `Authentication-Token` in headers***)

>Response Syntax
```json
{
    "message": "Successfully delete account", 
    "status": 200
}
```

### /users/\<username\>

* GET: User view other's profile (***Need `Authentication-Token` in headers***)

> Response Syntax
```json
{
    "message": "View doomdagger's profile", 
    "response": {
        "id": "572e6d091d41c858e69c86fd",
        "avatar_url": null, 
        "bio": null, 
        "birthday": null, 
        "current_login_at": 1462619088.0, 
        "gender": "unknown", 
        "learn_langs": [], 
        "location": null, 
        "name": "doomdagger", 
        "nationality": null, 
        "tagline": null, 
        "teach_langs": [], 
        "username": "doomdagger"
    }, 
    "status": 200
}
{
    "message": {
        "username": "haha does not exist"
    }, 
    "status": 404
}
```

### /users/upload

* PUT: User upload own avatar (***Need `Authentication-Token` in headers***)

> Request Syntax
```python
# This is not json. Uploading a file is special
{
    "image": ('imgres.jpg', open('/home/lihe/Desktop/imgres.jpg', 'rb'), 'image/jpg', {'Expires': '0'})
}
```
Response Syntax
```json
{
    "message": "File is saved successfully", 
    "status": 200
}
```
