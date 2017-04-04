# POST resources/{guid}/complex

### Description

Creating new complex type. 

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==|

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
|Authorization|	Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==|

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
|Authorization|	Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==|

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
|Authorization|	Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|pageSize|	no|	100|	int|	size of archive page|
|page|	no|	1|	int|	archive page|

### Example Request 

GET https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/complex/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements?pageSize=100&page=2

### Example Response

Status Code 200 Ok
```json
{  
     "measurement" : [  
          {  
              "value":"1231",
              "datetime":"634292263478068039"
           },
          {  
              "value":"13",
              "datetime":"634292263478068039"
           }
     ],
     "page": {
         "size":"100",
         "number":"2",
         "totalCount":"723"
     }
}
```