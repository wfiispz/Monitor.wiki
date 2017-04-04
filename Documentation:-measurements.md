# POST resources/{guid}/measurements

### Description

Sending measurements.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Example Request 

POST  https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements

```json
{ 
    "value" : "double",
    "date" : "DateTime” 
} 
```

### Example Response

Status Code 201 Created

# GET resources/{guid}/measurements

Getting measurements:
* resourceId  == null – all measurements.
* resourceId  != null – measurements from resource with given id.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|resourceId|	no|	null|	Guid|	|
|pageSize|	no|	100|	int|	size of archive page|
|page|	no|	1|	int|	archive page|


### Example Request 

GET https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements?pageSize=100&page=2


### Example Response

Status Code 200 Ok
```json
{  
     "measurement" : [  
          {  
              "id":"guid",
              "resourceId":"guid",
              "value":"double",
              "date":"DateTime"
           },
          {  
              "id":"guid",
              "resourceId":"guid",
              "value":"double",
              "date":"DateTime"
           }
     ],
     "page": {
         "size":"100",
         "number":"2",
         "totalCount":"723"
     }
}
```
# DELETE resources/{guid}/measurements

Deleting all measurements for one resource

### Headers

|Key|	Value|
|:-------------:|:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|resourceId|	yes|	-|	Guid|	resource id|

### Example Request 

DELETE https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements

Example Response
Status Code 200 Ok