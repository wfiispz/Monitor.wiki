# POST measurements/complex

### Descriptions

Creating new complex measurement. 

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Example Request 

POST https://www.example.com/measurements/complex 

```json
{ 
    "resourceId" : "guid",
    "frequency" : "int",
    "scope" : "int" 
} 
```

### Example Response

Status Code 201 Created
```json
{ 
    "id" : "guid", 
    "resourceId" : "guid",
    "frequency" : "int", 
    "scope" : "int" 
} 
```

# DELETE  measurements/complex/{id}

### Descriptions

Deleting complex measurements with given id.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|id|	yes|	-|	Guid|	|


### Example Request 

DELETE https://www.example.com/measurements/complex/guid 

### Example Response

Status Code 200 Ok.

# GET measurements/complex

### Descriptions

Getting complex measurements.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|pageSize|	no|	100|	int|	size of archive page|
|page|	no|	1|	int|	archive page|


### Example Request 

GET  https://www.example.com/measurements?resourceId=1123&pageSize=100&page=2
 
### Example Response

Status Code 200 Ok

```json
{  
     "measurements" : [  
          {  
              "id":"guid",
              "measurementsComplexId":"guid",
              "value":"double",
              "from":"dateTime",
              "to":"dateTime"
           },
          {  
              "id":"guid",
              "complexMeasurementsId":"guid",
              "value":"double",
              "from":"dateTime",
              "to":"dateTime"
           }
     ],
  "pageSize":"int",
  "page":"int"
}
```