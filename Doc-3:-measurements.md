# GET /measurements/

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic authorizationToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|pageSize|	no|	100|	int|	size of archive page|
|page|	no|	1|	int|	archive page|


### Example Request 

GET https://www.example.com/measurements?pageSize=100&page=2

### Example Response

Status Code 200 Ok
```json
{  
     "measurements" : [  
          {  
              "host":"http://example.com/resources/816c7446-3bf1-4087-9a9c-5f0a01dab0b5",
              "metric":"CPU",
              "unit":"%",
              "maxValue":100,
              "complex":false,
              "values":"http://example.com/resources/750f7da0-9565-4b48-a3bc-eeb9c8b3b8d5/values/"
           },
     ],
     "page": {
         "size":"1",
         "number":"2",
         "totalCount":"5"
     }
}
```
# GET /measurements/{guid}

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic authorizationToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|guid|	yes|	-|	guid|	identifier of measurements series|


### Example Request 

GET http://example.com/measurements/750f7da0-9565-4b48-a3bc-eeb9c8b3b8d5"

### Example Response

Status Code 200 Ok
```json
{  
              "host":"http://example.com/resources/816c7446-3bf1-4087-9a9c-5f0a01dab0b5",
              "metric":"CPU",
              "unit":"%",
              "complex":false,
              "values":"http://example.com/resources/750f7da0-9565-4b48-a3bc-eeb9c8b3b8d5/values/"
}
```

# GET measurements/{guid}/values

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic authorizationToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|guid|	yes|	-|	guid|	identifier of measurements series|
|from|	no|	current time minus 5 minutes|	string|	start time for chart|
|to|	no|	current time|	string|	end time for chart|


### Example Request 

GET https://www.example.com/measurements/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/values?from=2262354&to=2262354

### Example Response

Status Code 200 Ok
```json
{  
     "values" : [  
          {  
              "value":"1231",
              "datetime":"2009-06-15T13:45:00"
           },
          {  
              "value":"13",
              "datetime":"2009-06-15T13:46:00"
           }
     ]
}
```
# DELETE measurements/{guid}/values

Deleting all measurements for one resource

### Headers

|Key|	Value|
|:-------------:|:-------------:|
|Content-Type|	application/json|
|Authorization|	Basic authorizationToken|

### Example Request 

DELETE https://www.example.com/measurements/bd122f4e-e7d8-44d3-821b-9e73dc81c8c7/values

Example Response
Status Code 200 Ok
