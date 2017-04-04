# POST resources/{guid}/measurements/complex

### Description

Creating new complex type. 

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Example Request 

POST  https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements/complex

```json
{
  "operation" : "Summary",
  "description" : "temp per 5 min",
  "frequency" : "int",
  "scope" : "int" 
}
```

### Example Response
Status Code 201 Created

# DELETE  resources/{guid}/measurements/complex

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

DELETE https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements/complex

### Example Response

Status Code 200 Ok.

# GET /resources/{guid}/measurements/complex

### Descriptions

Getting complex measurements.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Example Request 

GET  https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements/complex
 
### Example Response

Status Code 200 Ok

```json
{  
     "measurements" : [  
          {
            "id":"guid",
            "operation" : "Summary",
            "description" : "temp per 5 min",
            "frequency" : "int",
            "scope" : "int" 
          },
          {
            "id":"guid",
            "operation" : "Summary",
            "description" : "temp per 5 min",
            "frequency" : "int",
            "scope" : "int" 
          }
     ]
}
```
