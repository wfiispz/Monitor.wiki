# POST resources

### Description
Registering new resource by Sensor before sending measurements. Response is information to UDP connection  

### Headers

|Key|Value|
| ------------- |:-------------:|
|Content-Type|application/json|
|Authorization|Basic authorizationToken|	

### Example Request 

POST https://www.example.com/resources 

```json
{ 
    "measurementType" : "temperature",
    "unit" : "degree Celsius",
    "name" : "MSI CPU temp monitor",
    "description" : " CPU temperature on MSI, intel i7..." 
} 
 ```
### Example Response

Status Code 201 Created
```json
{ 
    "domain" : "www.example.com",  
    "resourceId" : "bd122f4e-e7d8-44d3-821b-9e73dc81c8c7",
    "port" : "1000",
} 
```

# GET  resources

### Description

Getting list of resources for current user.

### Headers

|Key|Value|
| ------------- |:-------------:|
|Content-Type|application/json|
|Authorization|Basic authorizationToken|

### Parameters

|Name	|Required	|default	|data type	|description |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|name	|no	|-	|string	|resource name |
|pageSize	|no	|100	|int	|size of archive page|
|page	|no	|1	|int	| archive page |

### Example Request 

GET https://www.example.com/resources?name=MSI

### Example Response
Status Code 200 Ok
```json
{  
   "resources" : [  
      { 
         "id" : "bd122f4e-e7d8-44d3-821b-9e73dc81c8c7",  
         "name" : "MSI PC monitor",
         "description" : "PC (MSI, intel i7...)",
         "measurements": [
            "http://example.com/measurements/id/123",
            "http://example.com/measurements/id/124"
         ]
      }
   ],
  "page": {
    "size":"100",
    "number":"1",
    "totalCount":"1"
  }
}
```
# GET resources/{id}

### Description

Getting a resource with the given id

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic authorizationToken|

### Parameters

|Name	|Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|id	|yes|	-|	Guid|	resource id|

### Example Request 

GET https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7
  
### Example Response
Status Code 200 Ok.

```json
{ 
      "id" : "bd122f4e-e7d8-44d3-821b-9e73dc81c8c7",  
      "name" : "MSI PC monitor",
      "description" : "PC (MSI, intel i7...)",
      "measurements": [
         "http://example.com/measurements/id/123",
         "http://example.com/measurements/id/124
      ]
}
```

# DELETE  resources/{id}

### Description

Deleting a resource with the given id.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic authorizationToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
id|	yes|	-|	Guid|	resource id|

### Example Request 

DELETE https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7

### Example Response

Status Code 200 Ok.