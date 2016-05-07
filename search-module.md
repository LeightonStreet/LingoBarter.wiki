This page introduces `search` module.

## Restful Webservice

### /search

* POST: User search other users

> Request Syntax
```json
{
  "age_range": [
    0,
    20
  ],
  "page_id": 0, // default: 0
  "teach_langs": [
    {
      "language_id": "FR"
    },
    {
      "language_id": "IT",
      "level": 5 // can be ignored
    }
  ],
  "page_size": 30, // default: 20
  "nationality": [
    "China",
    "USA"
  ],
  "learn_langs": [
    {
      "language_id": "EN",
      "level": [ // default: [0, 5], can be ignored
        1,
        3
      ]
    },
    {
      "language_id": "DE"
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