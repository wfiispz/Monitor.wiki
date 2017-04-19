# OBSOLETE
This page is obsolete. No need to register users in Monitor.

# POST /register 

### Headers:

| Key	| Value|
| ------------- |:-------------:
| Content-Type      | application/json |

### Example Request 

POST https://www.example.com/regiser

```json
{ 
   "email" : "janusz@gmail.com", 
   "password" : "workingeffectivelywithlegacycode" 
}
```
 
### Example Response

Status Code 201 Created

# POST /login 

### Headers:

| Key	| Value|
| ------------- |:-------------:
| Content-Type      | application/json |

### Example Request 

POST https://www.example.com/login

```json
{ 
   "email" : "janusz@gmail.com", 
   "password" : "workingeffectivelywithlegacycode" 
} 
```
 
### Example Response

Status Code 200 OK