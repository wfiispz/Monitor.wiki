# POST resources/{guid}/complex

### Description

Creating new complex type. 

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Example Request 

POST  https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/complex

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

# DELETE  resources/{guid}/complex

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

DELETE https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/complex

### Example Response

Status Code 200 Ok.

# GET /resources/{guid}/complex

### Descriptions

Getting complex measurements.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Example Request 

GET  https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/complex
 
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
# GET /resources/{guid}/complex/{guid}/measurements

### Descriptions

Getting complex measurement value.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Example Request 

GET  https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/complex/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements
 
### Example Response

Status Code 200 Ok

```json
{  
     "measurements" : [  
          {
            "id":"bd122f4e-e7d8-44d3-821b-9e73dc81c8c7",
            "operation" : "Summary",
            "description" : "temp per 5 min",
            "frequency" : "5",
            "scope" : "1" 
          },
          {
            "id":"bd122f4e-e7d8-44d3-821b-9e73dc81c8c7",
            "operation" : "Summary",
            "description" : "temp per 5 min",
            "frequency" : "5",
            "scope" : "1" 
          }
     ]
}
```