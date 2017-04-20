# POST measurements/

### Description

Creating new complex type. 

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic authorizationToken|

### Example Request 

POST  https://www.example.com/measurements/

```json
{
  "baseMeasurement":"6935a87a-2588-4c21-9f96-b6b0c8bea58c",
  "description" : "temp per 5 min",
  "frequency" : "datetime",
  "windowsize" : "int" 
}
```

### Example Response
Status Code 201 Created

# DELETE  measurements/{guid}

### Descriptions

Deleting complex measurements with given id.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic authorizationToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|id|	yes|	-|	Guid|	|


### Example Request 

DELETE https://www.example.com/measuements/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/

### Example Response

Status Code 200 Ok.