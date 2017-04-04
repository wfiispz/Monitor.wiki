# POST resources

### Description
Adding new resource. Endpoint for Sensors.

### Headers

|Key|Value|
| ------------- |:-------------:|
|Content-Type|application/json|
|Authorization|Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==|	

### Example Request 

POST https://www.example.com/resources 

```josn
{ 
    "masurementType" : "temperature",
    "unit" : "degree Celsius",
    "name" : "MSI CPU temp monitor",
    "description" : " CPU temperature on MSI, intel i7..." 
} 
 ```
### Example Response

Status Code 201 Created
```json
{ 
    "udpData" : "www.example.com:bd122f4e-e7d8-44d3-821b-9e73dc81c8c7:1000",  
    "masurementType" : "temperature",
    "unit" : "degree Celsius",
    "name" : "MSI CPU temp monitor",
    "description" : " CPU temperature on MSI, intel i7..." 
} 
```

# GET  resources

### Description

Getting list of resources for current user

### Headers

|Key|Value|
| ------------- |:-------------:|
|Content-Type|application/json|
|Authorization|Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==|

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
   "sensors" : [  
      { 
         "id" : "bd122f4e-e7d8-44d3-821b-9e73dc81c8c7",  
         "masurementType" : "temperature",
         "unit" : "degree Celsius",
         "name" : "MSI CPU temp monitor",
         "description" : " CPU temperature on MSI, intel i7..." 
      }
   ],
  "page": {
    "size":"100",
    "number":"1",
    "totalCount":"723"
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
|Authorization|	Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==|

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
   "masurementType" : "temperature",
   "unit" : "degree Celsius",
   "name" : "MSI CPU monitor",
   "description" : "CPU temperature on MSI"
}
```

# DELETE  resources/{id}

### Description

Deleting a resource with the given id.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
id|	yes|	-|	Guid|	resource id|

### Example Request 

DELETE https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7

### Example Response

Status Code 200 Ok.