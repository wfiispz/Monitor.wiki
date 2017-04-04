# GET resources/{guid}/measurements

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

GET https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements?pageSize=100&page=2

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

# GET resources/{guid}/measurements

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|from|	yes|	-|	long|	start time for chart|
|to|	yes|	-|	long|	end time for chart|


### Example Request 

GET https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements?from=2262354&to=2262354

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
     ]
}
```
# DELETE resources/{guid}/measurements

Deleting all measurements for one resource

### Headers

|Key|	Value|
|:-------------:|:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==|

### Example Request 

DELETE https://www.example.com/resources/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/measurements

Example Response
Status Code 200 Ok