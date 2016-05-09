This page introduces `barter` module.

## Websocket Webservice

### Basic Logic

All endpoints need user to be log-in in order to have access. Below is client-side sample code written with [socket.io-client-java](https://github.com/socketio/socket.io-client-java).

```java
import io.socket.client.IO;
import io.socket.client.Socket;
import io.socket.emitter.Emitter;
import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;

/**
 * Created by lihe on 5/8/16.
 */
@SuppressWarnings("Duplicates")
public class App2 {
    public static void main(String[] args) throws Exception{
        String authToken = "ChFmVw.4h15p7BS2UGnk2FxDCFP7J3oDv4";
        IO.Options opts = new IO.Options();
        opts.forceNew = false;
        opts.reconnection = false;
        opts.query = "auth_token=" + authToken;
        final Socket socket = IO.socket("http://localhost:8080", opts);
        socket.on(Socket.EVENT_CONNECT, new Emitter.Listener() {
            public void call(Object... args) {
                System.out.println("connected!");
                JSONObject object = new JSONObject();
                try {
                    object.put("from_id", "572e68ad1d41c8588f50ddb3");
                } catch (JSONException e) {
                    e.printStackTrace();
                }
                socket.emit("add partner", object);
                // socket.emit("browse partners");
                // socket.emit("browse chats");
            }
        }).on("ret:add partner", new Emitter.Listener() {
            public void call(Object... args) {
                JSONObject obj = (JSONObject)args[0];
                System.out.println(obj);
            }
        }).on("ret:browse partners", new Emitter.Listener() {
            public void call(Object... args) {
                JSONArray obj = (JSONArray)args[0];
                System.out.println(obj);
            }
        }).on("ret:browse chats", new Emitter.Listener() {
            public void call(Object... args) {
                JSONArray obj = (JSONArray)args[0];
                System.out.println(obj);
            }
        }).on(Socket.EVENT_DISCONNECT, new Emitter.Listener() {
            public void call(Object... args) {
                System.out.println("You disconnect me");
            }
        });
        socket.connect();
    }
}
```

`auth_token` can only be obtained after user successfully login. Please save `auth_token` as global constant variable, so all other Classes can have access to it.


> Below are the full list of our events on server-side. The title of each section is the name of the event. After client-side triggers the server-side event, server-side event will try to send back the response by triggering client-side event with the naming convention: `ret:SERVER_SIDE_EVENT_NAME`. So, for each server-side event, you should define a correspondent client-side event with the specified event name. If a server-side event need another client-side event to be defined, you will see it in the following document.

###  `request new partner`

* Request Syntax

```json
{
  "to_id": "572e68ad1d41c8588f50ddb4"
}
```

* Response Syntax for callback event: `ret:request new partner`

```javascript
// newly created partner request, with to_user being populated
{
  "response": {
    "timestamp": 1.462829315E9,
    "status": "pending",
    "to_user": {
      "birthday": 1.3409424E9,
      "avatar_url": "/mediafiles/default-avatar.png",
      "location": {
        "type": "Point",
        "coordinates": [
          111.6,
          30.5
        ]
      },
      "current_login_at": 1.462766871E9,
      "id": "572e68ad1d41c8588f50ddb4",
      "username": "user2",
      "nationality": "UK",
      "bio": "I do teach and learn!!! Haha",
      "name": "user2",
      "teach_langs": [
        {
          "language_id": "Chinese Simplified",
          "level": 0
        },
        {
          "language_id": "English",
          "level": 0
        }
      ],
      "gender": "female",
      "learn_langs": [
        {
          "language_id": "Cantonese",
          "level": 5
        }
      ],
      "tagline": "You know what!!!????!!!!"
    }
  },
  "message": "Success!",
  "status": 200
}

{
  "message": "You cannot add yourself",
  "status": 403
}

{
  "message": "please tell me whom you want to request",
  "status": 400
}

{
  "message": "user with id:572e68ad1d41c8588f50ddb4 does not exist!",
  "status": 404
}

{
  "message": "This user is already your partner",
  "status": 409
}

{
  "message": "Same pending request exist! Please wait for other user",
  "status": 302
}
```

* Response Syntax for emitted event: `new partner request`

```javascript
{
  "timestamp": 1.462829315E9,
  "status": "pending",
  "from_user": {
    "birthday": 1.3409424E9,
    "avatar_url": "/mediafiles/default-avatar.png",
    "location": {
      "type": "Point",
      "coordinates": [
        121.6,
        30.5
      ]
    },
    "current_login_at": 1.462766613E9,
    "id": "572e68ad1d41c8588f50ddb3",
    "username": "user1",
    "nationality": "USA",
    "bio": "I do teach and learn",
    "name": "user1",
    "teach_langs": [
      {
        "language_id": "English",
        "level": 0
      }
    ],
    "gender": "male",
    "learn_langs": [
      {
        "language_id": "Chinese Simplified",
        "level": 2
      },
      {
        "language_id": "Cantonese",
        "level": 3
      }
    ],
    "tagline": "You know what????!!!!"
  }
}
```

###  `add partner`

* Request Syntax

```json
{
  "from_id": "572e68ad1d41c8588f50ddb3"
}
```

* Response Syntax for callback event: `ret:add partner`

```json
{
  "response": {
    "timestamp": 1.462829315E9,
    "status": "added",
    "from_user": {
      "birthday": 1.3409424E9,
      "avatar_url": "/mediafiles/default-avatar.png",
      "location": {
        "type": "Point",
        "coordinates": [
          121.6,
          30.5
        ]
      },
      "current_login_at": 1.462766613E9,
      "id": "572e68ad1d41c8588f50ddb3",
      "username": "user1",
      "nationality": "USA",
      "bio": "I do teach and learn",
      "name": "user1",
      "teach_langs": [
        {
          "language_id": "English",
          "level": 0
        }
      ],
      "gender": "male",
      "learn_langs": [
        {
          "language_id": "Chinese Simplified",
          "level": 2
        },
        {
          "language_id": "Cantonese",
          "level": 3
        }
      ],
      "tagline": "You know what????!!!!"
    },
    "chat": {
      "id": "573101ec1d41c806a8e59d1a",
      "name": "user1, user2",
      "last_updated": 1.462829548E9,
      "members": [
        {
          "id": "572e68ad1d41c8588f50ddb3",
          "avatar_url": "/mediafiles/default-avatar.png",
          "username": "user1",
          "name": "user1"
        },
        {
          "id": "572e68ad1d41c8588f50ddb4",
          "avatar_url": "/mediafiles/default-avatar.png",
          "username": "user2",
          "name": "user2"
        }
      ]
    }
  },
  "message": "Success!",
  "status": 200
}

{
  "message": "please tell me whom you want to add",
  "status": 400
}

{
  "message": "user with id:572e68ad1d41c8588f50ddb3 does not exist!",
  "status": 404
}

{
  "message": "partner request(from:572e68ad1d41c8588f50ddb3, to:572e68ad1d41c8588f50ddb4) does not exist",
  "status": 404
}
```

* Response Syntax for emitted event: `partner add`

```json
{
  "timestamp": 1.462829315E9,
  "status": "added",
  "to_user": {
    "birthday": 1.3409424E9,
    "avatar_url": "/mediafiles/default-avatar.png",
    "location": {
      "type": "Point",
      "coordinates": [
        111.6,
        30.5
      ]
    },
    "current_login_at": 1.462766871E9,
    "id": "572e68ad1d41c8588f50ddb4",
    "username": "user2",
    "nationality": "UK",
    "bio": "I do teach and learn!!! Haha",
    "name": "user2",
    "teach_langs": [
      {
        "language_id": "Chinese Simplified",
        "level": 0
      },
      {
        "language_id": "English",
        "level": 0
      }
    ],
    "gender": "female",
    "learn_langs": [
      {
        "language_id": "Cantonese",
        "level": 5
      }
    ],
    "tagline": "You know what!!!????!!!!"
  },
  "chat": {
    "id": "573101ec1d41c806a8e59d1a",
    "name": "user1, user2",
    "last_updated": 1.462829548E9,
    "members": [
      {
        "id": "572e68ad1d41c8588f50ddb3",
        "avatar_url": "/mediafiles/default-avatar.png",
        "username": "user1",
        "name": "user1"
      },
      {
        "id": "572e68ad1d41c8588f50ddb4",
        "avatar_url": "/mediafiles/default-avatar.png",
        "username": "user2",
        "name": "user2"
      }
    ]
  }
}
```

###  `reject partner`

* Request Syntax

```json
{
  "from_id": "572e68ad1d41c8588f50ddb3"
}
```

* Response Syntax for callback event: `ret:reject partner`

```json
{
  "response": {
    "timestamp": 1.462829315E9,
    "status": "rejected",
    "from_user": {
      "birthday": 1.3409424E9,
      "avatar_url": "/mediafiles/default-avatar.png",
      "location": {
        "type": "Point",
        "coordinates": [
          121.6,
          30.5
        ]
      },
      "current_login_at": 1.462766613E9,
      "id": "572e68ad1d41c8588f50ddb3",
      "username": "user1",
      "nationality": "USA",
      "bio": "I do teach and learn",
      "name": "user1",
      "teach_langs": [
        {
          "language_id": "English",
          "level": 0
        }
      ],
      "gender": "male",
      "learn_langs": [
        {
          "language_id": "Chinese Simplified",
          "level": 2
        },
        {
          "language_id": "Cantonese",
          "level": 3
        }
      ],
      "tagline": "You know what????!!!!"
    }
  },
  "message": "Success!",
  "status": 200
}

{
  "message": "please tell me whom you want to reject",
  "status": 400
}

{
  "message": "user with id:572e68ad1d41c8588f50ddb3 does not exist!",
  "status": 404
}

{
  "message": "partner request(from:572e68ad1d41c8588f50ddb3, to:572e68ad1d41c8588f50ddb4) does not exist",
  "status": 404
}
```

* Response Syntax for emitted event: `partner reject`

```json
{
  "timestamp": 1.462829315E9,
  "status": "rejected",
  "to_user": {
    "birthday": 1.3409424E9,
    "avatar_url": "/mediafiles/default-avatar.png",
    "location": {
      "type": "Point",
      "coordinates": [
        111.6,
        30.5
      ]
    },
    "current_login_at": 1.462766871E9,
    "id": "572e68ad1d41c8588f50ddb4",
    "username": "user2",
    "nationality": "UK",
    "bio": "I do teach and learn!!! Haha",
    "name": "user2",
    "teach_langs": [
      {
        "language_id": "Chinese Simplified",
        "level": 0
      },
      {
        "language_id": "English",
        "level": 0
      }
    ],
    "gender": "female",
    "learn_langs": [
      {
        "language_id": "Cantonese",
        "level": 5
      }
    ],
    "tagline": "You know what!!!????!!!!"
  }
}
```

###  `browse requests`

* Response Syntax for callback event: `ret:browse requests`

```json
{
  "response": [
    {
      "timestamp": 1.46277295E9,
      "status": "added",
      "from_user": {
        "birthday": 1.3409424E9,
        "avatar_url": "/mediafiles/default-avatar.png",
        "location": {
          "type": "Point",
          "coordinates": [
            121.6,
            30.5
          ]
        },
        "current_login_at": 1.462766613E9,
        "id": "572e68ad1d41c8588f50ddb3",
        "username": "user1",
        "nationality": "USA",
        "bio": "I do teach and learn",
        "name": "user1",
        "teach_langs": [
          {
            "language_id": "English",
            "level": 0
          }
        ],
        "gender": "male",
        "learn_langs": [
          {
            "language_id": "Chinese Simplified",
            "level": 2
          },
          {
            "language_id": "Cantonese",
            "level": 3
          }
        ],
        "tagline": "You know what????!!!!"
      }
    }
  ],
  "message": "Success!",
  "status": 200
}
```

###  `browse partners`

* Response Syntax for callback event: `ret:browse partners`

```json
{
  "response": [
    {
      "birthday": 1.3409424E9,
      "avatar_url": "/mediafiles/default-avatar.png",
      "location": {
        "type": "Point",
        "coordinates": [
          121.6,
          30.5
        ]
      },
      "current_login_at": 1.462766613E9,
      "id": "572e68ad1d41c8588f50ddb3",
      "username": "user1",
      "nationality": "USA",
      "bio": "I do teach and learn",
      "name": "user1",
      "teach_langs": [
        {
          "language_id": "English",
          "level": 0
        }
      ],
      "gender": "male",
      "learn_langs": [
        {
          "language_id": "Chinese Simplified",
          "level": 2
        },
        {
          "language_id": "Cantonese",
          "level": 3
        }
      ],
      "tagline": "You know what????!!!!"
    }
  ],
  "message": "Success!",
  "status": 200
}
```

###  `browse chats`

* Response Syntax for callback event: `ret:browse chats`

```json
{
  "response": [
    {
      "id": "573040e51d41c8e500993d87",
      "name": "user1, user2",
      "members": [
        {
          "id": "572e68ad1d41c8588f50ddb3",
          "avatar_url": "/mediafiles/default-avatar.png",
          "username": "user1",
          "name": "user1"
        },
        {
          "id": "572e68ad1d41c8588f50ddb4",
          "avatar_url": "/mediafiles/default-avatar.png",
          "username": "user2",
          "name": "user2"
        }
      ],
      "last_updated": 1.46277295E9
    }
  ],
  "message": "Success!",
  "status": 200
}
```


###  `send message`

* Request Syntax

```javascript
# text message
{
  "payload": "haha, I am soooo happy!!!",
  "type": "text",
  "to_chat": "572fdded1d41c8b50ea48877"
}
# voice message
{
  "payload": [1, 22, 33], # binary byte array
  "type": "voice",
  "to_chat": "573040e51d41c8e500993d87"
}
# image message
{
  "payload": [1, 22, 33], # binary byte array
  "type": "image",
  "to_chat": "573040e51d41c8e500993d87"
}
```

* Response Syntax for callback event: `ret:send message`

```json
{
  "message": "Message has been sent",
  "status": 200
}

{
  "message": "The chat:572fdded1d41c8b50ea48877 does not exist",
  "status": 404
}

{
  "message": "Message is not complete",
  "status": 400
}

{
  "message": "Unknown message type",
  "status": 400
}

{
  "message": "You do not belong to this chat:572fdded1d41c8b50ea48877",
  "status": 403
}
```

* Response Syntax for emitted event: `message send`

```javascript
# text message
{
  "timestamp": 1.462781265E9,
  "from_id": "572e68ad1d41c8588f50ddb3",
  "payload": "haha, I am soooo happy!!!",
  "type": "text",
  "to_chat": "573040e51d41c8e500993d87"
}
# voice message
{
  "timestamp": 1.462781625E9,
  "from_id": "572e68ad1d41c8588f50ddb3",
  "payload": "/mediafiles/user1/4087fca6b41f4b3a8da1d259fe23da51.amr", # audio file url
  "type": "voice",
  "to_chat": "573040e51d41c8e500993d87"
}
# image message
{
  "timestamp": 1.462781625E9,
  "from_id": "572e68ad1d41c8588f50ddb3",
  "payload": "/mediafiles/user1/4087fca6b41f4b3a8da1d259fe23da51.png", # image file url
  "type": "image",
  "to_chat": "573040e51d41c8e500993d87"
}
```

For the importance of `send message` event, I decide to add some sample client-side code for your reference.

```java
import io.socket.client.IO;
import io.socket.client.Socket;
import io.socket.emitter.Emitter;
import org.json.JSONException;
import org.json.JSONObject;

import java.io.*;

public class App {
    public static void main(String[] args) throws Exception {
        String authToken = "ChFlVQ.DXwpaQ8nE-_tZvn_sjfsAz6WAeg";
        IO.Options opts = new IO.Options();
        opts.forceNew = false;
        opts.reconnection = false;
        opts.query = "auth_token=" + authToken;
        final Socket socket = IO.socket("http://localhost:8080", opts);
        socket.on(Socket.EVENT_CONNECT, new Emitter.Listener() {
            public void call(Object... args) {
                System.out.println("connected!");
                JSONObject object = new JSONObject();
                try {
                    object.put("to_chat", "573040e51d41c8e500993d87");
                    object.put("type", "image");
                    FileInputStream fileInputStream = new FileInputStream("/home/lihe/Desktop/6743894.jpg");
                    ByteArrayOutputStream byteArrayOutputStream = new ByteArrayOutputStream();
                    DataOutputStream dataOutputStream = new DataOutputStream(byteArrayOutputStream);
                    byte[] data = new byte[4096];
                    int count = fileInputStream.read(data);
                    while (count != -1) {
                        dataOutputStream.write(data, 0, count);
                        count = fileInputStream.read(data);
                    }
                    byte[] ret = byteArrayOutputStream.toByteArray();
                    object.put("payload", ret);
                } catch (JSONException e) {
                    e.printStackTrace();
                } catch (FileNotFoundException e) {
                    e.printStackTrace();
                } catch (IOException e) {
                    e.printStackTrace();
                }
                System.out.println(object);
                socket.emit("send message", object);
            }
        }).on("ret:request new partner", new Emitter.Listener() {
            public void call(Object... args) {
                JSONObject obj = (JSONObject) args[0];
                System.out.println(obj);
            }
        }).on("ret:send message", new Emitter.Listener() {
            public void call(Object... args) {
                JSONObject obj = (JSONObject) args[0];
                System.out.println(obj);
            }
        }).on("message send", new Emitter.Listener() {
            public void call(Object... args) {
                JSONObject obj = (JSONObject) args[0];
                System.out.println(obj);
            }
        }).on(Socket.EVENT_DISCONNECT, new Emitter.Listener() {
            public void call(Object... args) {
                System.out.println("You disconnect me");
            }
        });
        socket.connect();
    }
}
```

###  `browse messages`

* Request Syntax

```json
{
  "page_size": "20",
  "page_id": "0",
  "to_chat": "573040e51d41c8e500993d87"
}
```

* Response Syntax for callback event: `ret:browse messages`

```json
{
  "response": [
    {
      "timestamp": 1.462783491E9,
      "from_id": "572e68ad1d41c8588f50ddb3",
      "payload": "haha, I am soooo happy!!!",
      "type": "text",
      "to_chat": "573040e51d41c8e500993d87"
    },
    {
      "timestamp": 1.462781625E9,
      "from_id": "572e68ad1d41c8588f50ddb3",
      "payload": "/mediafiles/user1/4087fca6b41f4b3a8da1d259fe23da51.png",
      "type": "image",
      "to_chat": "573040e51d41c8e500993d87"
    },
    {
      "timestamp": 1.462781265E9,
      "from_id": "572e68ad1d41c8588f50ddb3",
      "payload": "haha, I am soooo happy!!!",
      "type": "text",
      "to_chat": "573040e51d41c8e500993d87"
    }
  ],
  "message": "Success!",
  "status": 200
}

{
  "message": "please tell me which chat you want to browse",
  "status": 400
}

{
  "message": "please tell me page id",
  "status": 400
}

{
  "message": "please tell me page size",
  "status": 400
}

{
  "message": "chat with id:573040e51d41c8e500993d87 does not exist!",
  "status": 400
}
```

###  `fetch undelivered messages`

* Response Syntax for callback event: `ret:fetch undelivered messages`

```javascript
{
  "response": {
    // This is chat id, the content in response key is a map with key as chat id, value as message list ordered by timestamp
    "573040e51d41c8e500993d87": [
      {
        "timestamp": 1.462785122E9,
        "from_id": "572e68ad1d41c8588f50ddb3",
        "payload": "!!!!!!!!!!!!!!!What!!!!!!!",
        "type": "text",
        "to_chat": "573040e51d41c8e500993d87"
      },
      {
        "timestamp": 1.462785122E9,
        "from_id": "572e68ad1d41c8588f50ddb3",
        "payload": "/mediafiles/user1/45a3352192ed4d69a1dee6d92f021c2f.png",
        "type": "image",
        "to_chat": "573040e51d41c8e500993d87"
      }
    ]
  },
  "message": "Success!",
  "status": 200
}
```