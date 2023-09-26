## **Websocket**

url: wss://livechat.lb.chartbox.dev

There are two paths:

1- wss://livechat.lb.chartbox.dev/?path=public&id=

2- wss://livechat.lb.chartbox.dev/?path=private&token=

### **Chat**

response schema:

```tsx
export abstract class APIResponse<T> {
    event: Events;
    type: EventType;
    status?: number;
    err?: string;
    message?: string;
    data?: T;
}
```

event types:

```tsx
export enum EventType {
    REQUEST_RESPONSE = "request_response",
    SUBSCRIBE = "subscribe"
}
```

status codes for request_response event type: 

```tsx
[{
    status: 200,
    msg: "Success"
},
{
    status: 400,
    msg: "Bad Request"
},
{
    status: 403,
    msg: "Forbidden"
},
{
    status: 404,
    msg: "Not found"
}]
```

0- Get supports list

Note: not implemented yet 

payload: 

```json
{
    "event":"supportlist"
}
```

Example OK Response

```json
{
    "status": 200,
    "message": "Success",
    "data": {
        "supports": [
            {
                "_id": "6481c4290a6d5bd142452e49",
                "nickname": "محمد بخشی"
            },
            {
                "_id": "6481d6d10a6d5bd142452e4a",
                "nickname": "محمد میثاقی"
            }
        ]
    }
}
```

1.0- Unmoderated chats

```jsx
{
    "event": "unmoderated",
    "type": "subscribe",
    "status": 200,
    "message": "Success",
    "data": {
        "chats": [
            {
                "chat": "3",
                "message": [
                    {
                        "_id": "64eb53831ef674382ebacf3e",
                        "user": null,
                        "client": "3",
                        "msg": "put your message here"
                    }
                ]
            }
        ]
    }
}
```

Observer get chat list when connecting to the websocket

```jsx
{
    "event": "chatlist",
    "type": "subscribe",
    "status": 200,
    "message": "Success",
    "data": {
        "chats": [
            {
                "chat": "3",
                "message": [
                    {
                        "_id": "64eb53831ef674382ebacf3e",
                        "user": null,
                        "client": "3",
                        "msg": "put your message here"
                    }
                ]
            }
        ]
    }
}
```

1- User chat to support

payload: 

```json
{
    "event":"send2op",
    "data":{
        "msg":"put your message here"
    }
}
```

Example OK Response:

```json
{
		"event":"send2op",
		"type": "request_response"
    "status": 200,
    "message": "Success"
}
```

error status codes: 403,400

 Supports that are online get the message in this format:

```json
{
	"event":"new_message",
	"type":"subscribe",
	"data":{
        "chat": "e8db449f-e421-4787-8c44-2cf380395798",
        "msg": "I need help",
        "date": "2023-06-24T08:41:17.658Z",
				"user": null,
        "client": "riT6vv"
    }
}
```

or

```json
{
    "event": "new_message",
    "type": "subscribe",
    "status": 200,
    "message": "Success",
    "data": {
        "chat": "64c7a46709065d7f8496f546",
        "msg": "this message is for admin",
        "date": "2023-08-14T08:59:02.742Z",
        "user": {
            "firstName": "",
            "lastName": "",
            "type": "client"
        },
        "client": null
    }
}
```

2- Support join chat: If a support wants to chat with a user first should join the chat using chat ID.

payload:

```json
	{
	    "event":"joinchat",
	    "data":{
	        "chat":"put the chat ID here"
	    }
	}
```

Example OK Response:

```json
{
		"event":"joinchat",
		"type": "request_response",
    "status": 200,
    "message": "Success"
}
```

error status codes: 403,400,404

3- Support chat user: If a support wants to chat with a user after joining the chat should use this payload.

payload:

```json
{
    "event":"send2user",
    "data":{
        "msg":"put your message here",
        "chat":"put the chat ID here"
    }
}
```

Example OK Response:

```json
{
		"event":"send2user",
		"type": "request_response",
    "status": 200,
    "message": "Success"
}
```

error status codes: 403,400,404

Supports and User that are in this chat get this message:

```json
{
    "event":"new_message",
		"type":"subscribe",
    "data":{
        "chat": "e8db449f-e421-4787-8c44-2cf380395798",
        "msg": "I need help",
        "date": "2023-06-24T08:41:17.658Z",
				"user": {
            "firstName": "bakhshi",
            "lastName": "mohammad",
            "type": "support"
        },
        "client": null
    }
}
```

3.1-Support end chat: If support wants to end a chat can use this event

```jsx
{
	"event":"endChat",
	"data":{
	    "chat":"1"
	}
}
```

Example OK Response:

```jsx
{
    "event": "endchat",
    "type": "request_response",
    "status": 200,
    "message": "Success"
}
```

error status codes: 403,400,404

4- You can use this payload to inform supports that are in chat that the user is typing or stopped typing. you just put true or false in as typing value.

payload:

```json
{
    "event":"usertyping",
    "data":{
        "typing": // true or false
    }
}
```

Example OK Response:

```json
{
		"event":"usertyping",
		"type": "request_response",
    "status": 200,
    "message": "Success"
}
```

error status codes: 403,400

Supports that joined the chat get these messages:

```json
{
    "event":"user_typing",
		"type":"subscribe",
    "data":{
        "chat": "e8db449f-e421-4787-8c44-2cf380395798",
		    "user": {
            "firstName": "",
            "lastName": "",
            "type": "client"
        },
        "client": null
    }
}
```

```
{
    "event":"user_stop_typing",
		"type":"subscribe",
    "data":{
        "chat": "e8db449f-e421-4787-8c44-2cf380395798",
	      "user": {
            "firstName": "",
            "lastName": "",
            "type": "client"
        },
        "client": null
    }
}
```

5- You can use this payload to inform other supports and user in a chat that this support is typing or stopped typing.

payload:

```json
{
    "event":"optyping",
    "data":{
        "typing":// true or false,
        "chat":"put chat ID here"
    }
}
```

Example OK Response:

```json
{
		"event":"optyping",
		"type": "request_response",
    "status": 200,
    "message": "Success"
}
```

error status codes: 403,400,404

Supports and user that joined the chat get these messages:

```json
{
    "event":"support_typing",
		"type":"subscribe",
    "data":{
        "user": {
            "firstName": "bakhshi",
            "lastName": "mohammad",
            "type": "support"
        },
        "client": null
        "chat": "6481c4290a6d5bd142452e49"
    }
}
```

```json
{
    "event":"support_stop_typing",
		"type":"subscribe",
    "data":{
        "user": {
            "firstName": "bakhshi",
            "lastName": "mohammad",
            "type": "support"
        },
        "client": null
        "chat": "6481c4290a6d5bd142452e49"
    }
}
```

6-  chat history for client

payload:

```json
{
    "event":"userhistory",
    "data":{
        "numberOfChats":5,
        "date":"2023-06-24T09:14:11.145+00:00"
    }
}
```

Example OK Response

```json
{
		"event":"userhistory",
		"type":"request_response",
    "status": 200,
    "message": "Success",
    "data": {
        "messages": [
            {
                "_id": "6496a519249c906c6e08eeb4",
                "user": null,
                "client": "e8db449f-e421-4787-8c44-2cf380395798",
                "msg": "I need help",
                "date": "2023-06-24T08:11:05.082Z"
            },
            {
                "_id": "6496aa09249c906c6e08eeb6",
                "user": {
            "firstName": "bakhshi",
            "lastName": "mohammad",
            "type": "support"
        },
        "client": null
                "msg": "What is your problem",
                "date": "2023-06-24T08:32:09.066Z"
            },
            {
                "_id": "6496ac7f31ee1810d1d2fddf",
              "user": {
		            "firstName": "bakhshi",
			          "lastName": "mohammad",
                "type": "support"
            },
        "client": null
                "msg": "What is your problem",
                "date": "2023-06-24T08:42:39.863Z"
            },
            {
                "_id": "6496b0d90deae41326a37824",
                "user": null,
                "client": "e8db449f-e421-4787-8c44-2cf380395798",
                "msg": "I need help",
                "date": "2023-06-24T09:01:13.083Z"
            },
            {
                "_id": "6496b3a1646e8823df742f37",
                "user": null,
                "client": "e8db449f-e421-4787-8c44-2cf380395798",
                "msg": "I ",
                "date": "2023-06-24T09:13:05.886Z"
            }
        ]
    }
}
```

error status codes: 400

7- chat history for support

payload:

```json
{
    "event":"ophistory",
    "data":{
        "chat":"e8db449f-e421-4787-8c44-2cf380395798",
        "numberOfChats":5,
        "date":"2023-06-24T09:14:11.145+00:00"
    }
}
```

Example Response

```json
{
	  "event":"ophistory",
		"type":"request_response",
    "status": 200,
    "message": "Success",
    "data": {
        "messages": [
            {
                "_id": "6496a519249c906c6e08eeb4",
                "user": null,
                "client": "e8db449f-e421-4787-8c44-2cf380395798",
                "msg": "I need help",
                "date": "2023-06-24T08:11:05.082Z"
            },
            {
                "_id": "6496aa09249c906c6e08eeb6",
                "user": {
                 "user": {
		            "firstName": "bakhshi",
	            "lastName": "mohammad",
	            "type": "support"
			        },
	        "client": null
                },
                "client": null,
                "msg": "What is your problem",
                "date": "2023-06-24T08:32:09.066Z"
            },
            {
                "_id": "6496ac7f31ee1810d1d2fddf",
              "user": {
            "firstName": "bakhshi",
            "lastName": "mohammad",
            "type": "support"
        },
        "client": null
                "msg": "What is your problem",
                "date": "2023-06-24T08:42:39.863Z"
            },
            {
                "_id": "6496b0d90deae41326a37824",
                "user": null,
                "client": "e8db449f-e421-4787-8c44-2cf380395798",
                "msg": "I need help",
                "date": "2023-06-24T09:01:13.083Z"
            },
            {
                "_id": "6496b3a1646e8823df742f37",
                "user": null,
                "client": "e8db449f-e421-4787-8c44-2cf380395798",
                "msg": "I ",
                "date": "2023-06-24T09:13:05.886Z"
            }
        ]
    }
}
```

error status codes: 400,404

### Channel

1- Join channel

payload:

```json
{
    "event":"joinchannel",
    "data":{
        "channel":"loby"
    }
}
```

Example OK Response:

```json
{
		"event":"joinchannel",
		"type":"request_response",
    "status": 200,
    "message": "Success"
}
```

error status codes: 403,404,400

2- Send message to channel

payload:

```json
{
    "event":"send2channel",
    "data":{
        "channel":"loby",
        "msg":"I am in channel"
    }
}
```

Example OK Response:

```json
{
		"event":"send2channel",
		"type":"request_response",
    "status": 200,
    "message": "Success"
}
```

error status codes: 403,404

Supports and clients that joined to this channel get this message

```json
{
    "event":"channel_message",
		"type":"subscribe",
    "data":{
        "channel": "loby",
        "msg": "I am in channel",
        "date": "2023-06-24T10:26:20.322Z",
				"user": {
            "firstName": "bakhshi",
            "lastName": "mohammad",
            "type": "support"
        }
    }
}
```

3- channel typing

payload:

```json
{
    "event":"channeltyping",
    "data":{
        "channel":"loby",
        "typing": // true or false
    }
}
```

Example OK Response:

```json
{
		"event":"channeltyping",
		"type":"request_respones"
    "status": 200,
    "message": "Success"
}
```

error status codes: 403,400,404

Users that joined to this channel get this message

```json
{
    "event":"channel_typing",
		"type":"subscribe",
    "data":{
        "user": {
            "firstName": "bakhshi",
            "lastName": "mohammad",
            "type": "support"
        }
        "channel": "loby"
    }
}
```

```json
{
    "event":"channel_stop_typing",
		"type":"subscribe",
    "data":{
        "user": {
            "firstName": "bakhshi",
            "lastName": "mohammad",
            "type": "support"
        }
        "channel": "loby"
    }
]
```

4- Channel history

payload:

```json
{
    "event":"channelhistory",
    "data":{
        "channel":"loby",
        "numberOfChats": 5,
        "date": "2023-06-25T10:26:20.322+00:00"
    }
}
```

Example Response:

```json
{
    "status": 200,
    "message": "Success",
		"event": "channelhistory",
     "type": "request_response",
    "data": {
        "messages": [
            {
                "_id": "6496bb0c6785d48d0f96eaac",
             "user": {
            "firstName": "bakhshi",
            "lastName": "mohammad",
            "type": "support"
        },
        "client": null
                "msg": "I am in channel",
                "date": "2023-06-24T09:44:44.540Z"
            },
            {
                "_id": "6496c4cc1ef0419928882a1b",
               "user": {
            "firstName": "bakhshi",
            "lastName": "mohammad",
            "type": "support"
        },
        "client": null
                "msg": "hello every one",
                "date": "2023-06-24T10:26:20.322Z"
            }
        ]
    }
}
```

error status codes: 403,400,404

### FAQ

1- FAQ suggestions: here you can get main FAQ questions.

payload:

```json
{
    "event":"faq_suggestions"
}
```

Example OK response

```json
{
    "status": 200,
		"type":"request_response",
		"event":"faq_suggestions",
    "message": "Success",
    "data": {
        "questions": [
            {
                "_id": "649416750493b3c4a96b6168",
                "question": "Which Exchanges can I trade on?"
            },
            {
                "_id": "6494177e0493b3c4a96b616a",
                "question": "What is a stop order?"
            },
            {
                "_id": "6494177e0493b3c4a96b616b",
                "question": "Can I buy Investment Funds?"
            },
            {
                "_id": "6494177e0493b3c4a96b616c",
                "question": "Exchange Traded Products"
            }
        ]
    }
}
```

2- FAQ answer: you can get answer of a FAQ using FAQ id or search in FAQs

payload:

```
{
    "event":"faq_answer",
    "data":{
        "FAQid":"649416750493b3c4a96b6168"
    }
}
```

```json
{
    "event":"faq_answer",
    "data":{
        "query":"exchanges"
    }
}
```

Example OK response

```json
{
		"event":"faq_answer",
		"type":"request_response",
    "status": 200,
    "message": "Success",
    "data": {
        "answers": [
            {
                "_id": "6494187c0493b3c4a96b6173",
                "msg": "With Swissquote you can trade equities listed on 30+ exchanges in North America, Europe and the Asia-Pacific. The exchanges include the following markets:",
                "priority": 1
            },
            {
                "_id": "649418f30493b3c4a96b6174",
                "priority": 2,
                "file": {
                    "_id": "649406d50493b3c4a96b612b",
                    "type": "video",
                    "filename": "test.mp4",
                    "url": "http://localhost:3002/videos/test.mp4"
                }
            },
            {
                "_id": "649419790493b3c4a96b6179",
                "msg": "Germany XETRA, Frankfort Stock Exchange, Stuttgart Stock Exchange, Munich Stock Exchange, Berlin Stock Exchange, Dusseldorf Stock Exchange, Hamburg Stock Exchange, Hannover Stock Exchange",
                "priority": 3,
                "refrences": [
                    {
                        "_id": "6494177e0493b3c4a96b616b",
                        "question": "Can I buy Investment Funds?"
                    }
                ]
            }
        ]
    }
}
```

error status codes: 400

3- FAQ history:

```json
{
    "event":"faq_history",
    "data":{
        "date":"2023-06-25T12:00:27.793+00:00",
        "numberOfChats":5
    }
}
```

Example OK response

```json
{
		"event":"faq_history",
		"type":"request_response",
    "status": 200,
    "message": "Success",
    "data": {
        "messages": [
            {
                "_id": "6496d769e4e154602cb3e3ad",
                "user": null,
                "client": "e8db449f-e421-4787-8c44-2cf380395798",
                "msg": "Which Exchanges can I trade on?",
                "date": "2023-06-24T11:45:45.510Z"
            },
            {
                "_id": "6496d769e4e154602cb3e3b2",
                "user": null,
                "client": null,
                "msg": "With Swissquote you can trade equities listed on 30+ exchanges in North America, Europe and the Asia-Pacific. The exchanges include the following markets:",
                "date": "2023-06-24T11:45:45.527Z"
            },
            {
                "_id": "6496d769e4e154602cb3e3b3",
                "user": null,
                "client": null,
                "file": {
                    "_id": "649406d50493b3c4a96b612b",
                    "type": "video",
                    "filename": "test.mp4",
                    "url": "http://localhost:3002/videos/test.mp4"
                },
                "date": "2023-06-24T11:45:45.528Z"
            },
            {
                "_id": "6496d769e4e154602cb3e3b4",
                "user": null,
                "client": null,
                "msg": "Germany XETRA, Frankfort Stock Exchange, Stuttgart Stock Exchange, Munich Stock Exchange, Berlin Stock Exchange, Dusseldorf Stock Exchange, Hamburg Stock Exchange, Hannover Stock Exchange",
                "date": "2023-06-24T11:45:45.529Z"
            },
            {
                "_id": "6496da99f10afef813b93415",
                "user": null,
                "client": "e8db449f-e421-4787-8c44-2cf380395798",
                "msg": "What is a stop order?",
                "date": "2023-06-24T11:59:21.016Z"
            }
        ]
    }
}
```

error status codes: 400

### Tutorials

1- Get video tutorials categories

payload:

```json
{
    "event":"tutorial_categories"
}
```

Example OK response

```json
{
		"event":"tutorial_categories",
		"type":"request_response",
    "status": 200,
    "message": "Success",
    "data": {
        "categories": [
            {
                "_id": "649407780493b3c4a96b612d",
                "name": "category1",
                "label": "Category 1"
            },
            {
                "_id": "6494080f0493b3c4a96b6150",
                "name": "category2",
                "label": "Category 2"
            },
            {
                "_id": "6494080f0493b3c4a96b6151",
                "name": "category3",
                "label": "Category 3"
            },
            {
                "_id": "6494080f0493b3c4a96b6152",
                "name": "category4",
                "label": "Category 4"
            }
        ]
    }
}
```

2-Get video tutorials of a category or if category is not provided get all videos

```json
{
    "event":"tutorial_contents",
    "data":{
        "categroyID":"649407780493b3c4a96b612d"
    }
}
```

```json
{
		"event":"tutorial_categories",
		"type":"request_response",
    "status": 200,
    "message": "Success",
    "data": {
        "category": {
            "name": "category1",
            "label": "Category 1"
        },
        "files": [
            {
                "_id": "649406d50493b3c4a96b612b",
                "type": "video",
                "filename": "test.mp4",
                "alt": null,
                "url": "http://localhost:3002/videos/test.mp4"
            },
            {
                "_id": "649409420493b3c4a96b6158",
                "type": "video",
                "filename": "test4.mp4",
                "alt": null,
                "url": "http://localhost:3002/videos/test4.mp4"
            },
            {
                "_id": "6494096b0493b3c4a96b615a",
                "type": "video",
                "filename": "test5.mp4",
                "alt": null,
                "url": "http://localhost:3002/videos/test5.mp4"
            }
        ]
    }
}
```

### Quiz

1- Get quiz list.

payload: 

```json
{
    "event":"quiz_list"
}
```

Example OK response

```json
{
		"event":"quiz_list",
		"type":"request_response",
    "status": 200,
    "message": "Success",
    "data": {
        "quizzes": [
            {
                "_id": "649432bc0493b3c4a96b6187",
                "titile": "math",
                "questions": [
                    {
                        "question": "what is 2+2?",
                        "options": [
                            {
                                "option": "2",
                                "isCorrect": false
                            },
                            {
                                "option": "3",
                                "isCorrect": false
                            },
                            {
                                "option": "4",
                                "isCorrect": true
                            },
                            {
                                "option": "5",
                                "isCorrect": false
                            }
                        ]
                    },
                    {
                        "question": "what is 2+3?",
                        "options": [
                            {
                                "option": "2",
                                "isCorrect": false
                            },
                            {
                                "option": "3",
                                "isCorrect": false
                            },
                            {
                                "option": "4",
                                "isCorrect": true
                            },
                            {
                                "option": "5",
                                "isCorrect": true
                            }
                        ]
                    }
                ]
            }
        ]
    }
}
```

2- Get one quiz 

payload:

```json
{
    "event":"quiz",
    "data":{
        "quizID":"649432bc0493b3c4a96b6187"
    }
}
```

Example OK response

```json
{
		"event":"quiz",
		"type":"request_response",
    "status": 200,
    "message": "Success",
    "data": {
        "quiz": {
            "_id": "649432bc0493b3c4a96b6187",
            "titile": "math",
            "questions": [
                {
                    "question": "what is 2+2?",
                    "options": [
                        {
                            "option": "2",
                            "isCorrect": false
                        },
                        {
                            "option": "3",
                            "isCorrect": false
                        },
                        {
                            "option": "4",
                            "isCorrect": true
                        },
                        {
                            "option": "5",
                            "isCorrect": false
                        }
                    ]
                },
                {
                    "question": "what is 2+3?",
                    "options": [
                        {
                            "option": "2",
                            "isCorrect": false
                        },
                        {
                            "option": "3",
                            "isCorrect": false
                        },
                        {
                            "option": "4",
                            "isCorrect": true
                        },
                        {
                            "option": "5",
                            "isCorrect": true
                        }
                    ]
                }
            ]
        }
    }
}
```

3- Answer quiz: To answer a quiz you should provide quiz ID and answer of quiz in base64 format that splitted with a dot from quiz key that is give to front and you should convert it to base64 format

answer example:

```json
{
    "numberOfCorrectAnswers":1,
    "answers":[
        {
            "question":"what is 2+2?",
            "correctAnswer":"4"
        }
    ]
}
```

payload:

```json
{
    "event":"quiz_answer",
    "data":{
        "quizID":"649432bc0493b3c4a96b6187",
        "answer":"ewogICAgIm51bWJlck9mQ29ycmVjdEFuc3dlcnMiOjEsCiAgICAiYW5zd2VycyI6WwogICAgICAgIHsKICAgICAgICAgICAgInF1ZXN0aW9uIjoid2hhdCBpcyAyKzI/IiwKICAgICAgICAgICAgImNvcnJlY3RBbnN3ZXIiOiI0IgogICAgICAgIH0KICAgIF0KfQ==.RjVDQjNGQjNCNzM4MjdFOTQzNDJFMTY1QzI0QkU="
    }
}
```

Example OK response

```tsx
{
		"event":"quiz_answer",
		"type":"request_response",
    "status": 200,
    "message": "Success",
}

```