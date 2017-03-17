# POST measurements

### Description

Sending measurements.

### Headers

|Key|	Value|
| ------------- |:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Example Request 

POST  https://www.example.com/measurements

```json
{ 
    "resourceId" : "guid", 
    "value" : "double",
    "date" : "DateTime” 
} 
```

### Example Response

Status Code 201 Created

# GET measurements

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
|resourceId|	no|	null|	Guid|	Id zasobu dla którego chcemy dostać pomiary.|
|pageSize|	no|	100|	int|	Rozmiar strony|
|page|	no|	1|	int|	Numer strony|


### Example Request 

GET  https://www.example.com/measurements?resourceId=1123&pageSize=100&page=2
 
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
  "pageSize":"int",
  "page":"int"
}
```
# DELETE measurements

Usuwanie pomiarów danego zasoby.
### Headers

|Key|	Value|
|:-------------:|:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Parameters

Name	Required	default	data type	description
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
resourceId	yes	-	Guid	Id zasobu którego pomiary są czyszczone.

### Example Request 

DELETE https://www.example.com/measurements?resourceId=guid

Example Response
Status Code 200 Ok

# DELETE  measurements/{id}

Usuwanie pomiaru o podanym id.

### Headers

|Key|	Value|
|:-------------:|:-------------:|
|Content-Type|	application/json|
|Authorization|	Bearer accessToken|

### Parameters

|Name|	Required|	default|	data type|	description|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|id|	yes|	-|	Guid|	|

### Example Request

DELETE https://www.example.com/measurements/guid 

### Example Response

Status Code 200 Ok
