This page introduces `search` module.

## Restful Webservice

### /search

* POST: User search other users

> Request Syntax
```javascript
{
  "age_range": [
    0,
    20
  ],
  "page_id": 0, // default: 0
  "teach_langs": [
    {
      "language_id": "French"
    },
    {
      "language_id": "Italian",
      "level": 5 // will not be used, can be ignored
    }
  ],
  "page_size": 30, // default: 20
  "nationality": [
    "China",
    "USA"
  ],
  "learn_langs": [
    {
      "language_id": "English",
      "level": [ 
        1,
        3
      ]
    },
    {
      "language_id": "German" // level can be ignored, default: [0, 5]
    }
  ],
  "has_bio": true
}
```
Response Syntax
```javascript
{
    "message": "Successfully search users.", 
    "response": {
        "response": []  // User list, same content with GET:/users/<username>
    }, 
    "status": 200
}
```