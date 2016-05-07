This page introduces `common` module.

## RESTFul Webservice

### /languages

* GET

> Response Syntax
```json
{
    "message": "Successfully fetch all languages", 
    "response": {
        "Arabic": {
            "abbrev": "AR", 
            "id": "572e67dc1d41c857aaa62348", 
            "name": "Arabic", 
            "u_name": "\u0627\u0644\u0639\u0631\u0628\u064a\u0629"
        }, 
        "Cantonese": {
            "abbrev": "CN", 
            "id": "572e67dc1d41c857aaa6233f", 
            "name": "Cantonese", 
            "u_name": "\u7ca4\u8bedCanton"
        }, 
        "Chinese Simplified": {
            "abbrev": "CN", 
            "id": "572e67dc1d41c857aaa6233d", 
            "name": "Chinese Simplified", 
            "u_name": "\u4e2d\u6587(\u7b80\u4f53)"
        }, 
        "Chinese Traditional": {
            "abbrev": "CN", 
            "id": "572e67dc1d41c857aaa6233e", 
            "name": "Chinese Traditional", 
            "u_name": "\u4e2d\u6587(\u7e41\u4f53)"
        }, 
        "English": {
            "abbrev": "EN", 
            "id": "572e67dc1d41c857aaa6233c", 
            "name": "English", 
            "u_name": "English"
        }, 
        "French": {
            "abbrev": "FR", 
            "id": "572e67dc1d41c857aaa62343", 
            "name": "French", 
            "u_name": "Fran\u00e7ais"
        }, 
        "German": {
            "abbrev": "DE", 
            "id": "572e67dc1d41c857aaa62345", 
            "name": "German", 
            "u_name": "Deutsch"
        }, 
        "Italian": {
            "abbrev": "IT", 
            "id": "572e67dc1d41c857aaa62346", 
            "name": "Italian", 
            "u_name": "Italiano"
        }, 
        "Japanese": {
            "abbrev": "JP", 
            "id": "572e67dc1d41c857aaa62340", 
            "name": "Japanese", 
            "u_name": "\u65e5\u672c\u8a9e"
        }, 
        "Korean": {
            "abbrev": "KR", 
            "id": "572e67dc1d41c857aaa62341", 
            "name": "Korean", 
            "u_name": "\ud55c\uad6d\uc5b4"
        }, 
        "Portuguese": {
            "abbrev": "PT", 
            "id": "572e67dc1d41c857aaa62344", 
            "name": "Portuguese", 
            "u_name": "Portugu\u00eas"
        }, 
        "Russian": {
            "abbrev": "RU", 
            "id": "572e67dc1d41c857aaa62347", 
            "name": "Russian", 
            "u_name": "\u0420\u0443\u0441\u0441\u043a\u0438\u0439"
        }, 
        "Spanish": {
            "abbrev": "ES", 
            "id": "572e67dc1d41c857aaa62342", 
            "name": "Spanish", 
            "u_name": "Espa\u00f1ol"
        }
    }, 
    "status": 200
}
```