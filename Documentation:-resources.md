# POST resources

### Description
Adding new resource

### Headers

|Key|Value|
| ------------- |:-------------:|
|Content-Type|application/json|
|Authorization|Bearer accessToken|	

### Example Request 

POST https://www.example.com/resources 

```josn
{ 
    "masurementType" : "string",
    "unit" : "string",
    "name" : "string",
    "description" : "string" 
} 
 ```
### Example Response

Status Code 201 Created
```json
{ 
    "id" : "guid", 
    "masurementType" : "string",
    "name" : "string",
    "unit" : "string",
    "description" : "string" 
} 
```

# GET  resources

### Description

Getting list of resources for current user

### Headers

|Key|Value|
| ------------- |:-------------:|
|Content-Type|application/json|
|Authorization|Bearer accessToken|

### Parameters

|Name	|Required	|default	|data type	|description |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|name	|no	|-	|string	|resource name |
|pageSize	|no	|100	|int	|size of archive page|
|page	|no	|1	|int	| archive page |

### Example Request 

GET https://www.example.com/resources?name=r2d2

### Example Response
Status Code 200 Ok
```json
{  
   "sensors" : [  
      { 
         "id" : "guid", 
         "name" : "string",
         "masurementType" : "string",
         "unit" : "string",
         "description" : "string" 
      }
   ],
  "pageSize":"int",
  "page":"int"
}
```
# GET resources/{id}

### Description

Getting a resource with the given id

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Parameters

|Name	|Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|id	|yes|	-|	Guid|	resource id|

### Example Request 

GET https://www.example.com/resources/1231
  
### Example Response
Status Code 200 Ok.

```json
{ 
   "id" : "guid", 
   "masurementTypeId" : "guid",
   "unit" : "string",
   "description" : "string" 
}
```

# DELETE  resources/{id}

### Description

Deleting a resource with the given id.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
id|	yes|	-|	Guid|	resource id|

### Example Request 

DELETE https://www.example.com/resources/1231

### Example Response

Status Code 200 Ok.