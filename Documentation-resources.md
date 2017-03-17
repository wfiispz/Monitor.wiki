# POST resources

# Description
Adding new resource

# Headers

|Key|Value|
| ------------- |:-------------:|
|Content-Type|application/json|
|Authorization|Bearer accessToken|	

accessToken - token otrzymany przy logowaniu

### Example Request 

POST https://www.example.com/resources 

```josn
{ 
    "masurementType" : "string",
    "unit" : "string",
    "name" : "string",
    "description" : "string" 
} 
 ```
### Example Response

Status Code 201 Created
```json
{ 
    "id" : "guid", 
    "masurementType" : "string",
    "name" : "string",
    "unit" : "string",
    "description" : "string" 
} 
```


# GET  resources

# Description
Getting list of resources for current user

### Headers

|Key|Value|
| ------------- |:-------------:|
|Content-Type|application/json|
|Authorization|Bearer accessToken|

### Parameters

|Name	|Required	|default	|data type	|description
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
|name	|no	|-	|string	|Nazwa zasobu – może być jej część
|pageSize	|no	|100	|int	|Rozmiar strony
|page	|no	|1	|int	|strona

### Example Request 
GET https://www.example.com/resources?name=r2d2

  
### Example Response
Status Code 200 Ok
```json
{  
   "sensors" : [  
      { 
         "id" : "guid", 
         "name" : "string",
         "masurementType" : "string",
         "unit" : "string",
         "description" : "string" 
      }
   ],
  "pageSize":"int",
  "page":"int"
}
```