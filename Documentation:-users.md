# POST users/register 

### Headers:

| Key	| Value|
| ------------- |:-------------:
| Content-Type      | application/json |

### Example Request 

POST https://www.example.com/users/regiser

```json
{ 
   "name" : "string", 
   "email" : "string", 
   "password" : "string", 
}
```
 
### Example Response

Status Code 201 Created

# POST users/login 

### Headers:

| Key	| Value|
| ------------- |:-------------:
| Content-Type      | application/json |

### Example Request 

POST https://www.example.com/users/login

```json
{ 
   "email" : "string", 
   "password" : "string" 
} 
```
 
### Example Response
Status Code 200 OK
```json
{ 
   "accessToken" : "sAAAAAJpZAAZAAAAQWg5Zy8wMkpURSt6VkFNb21UUERhQT09AAJ1c2VySWQAQgAAAGM4NGY3ZGYzY2Y0OTQ2Yjc4NzY2MTI2MWNkOTlhOWM2LWY5MjA3NDllNWNhNzRlNzU5OWFiOGIyYTBhOGIwNTNkABB0eXBlAAAAAAASZXhwaXJlc09uABM5OLQcbdQIAnNjb3BlABQAAAB1c2VyIGVtcGxveWVlIGFkbWluAAA=.KjgW77+9Ru+/ve+/ve+/ve+/vSXvv73vv71tfl/vv73vv70Ad1Lvv71777+9TB7vv71tV2MA77+9LQ=="
}
```
