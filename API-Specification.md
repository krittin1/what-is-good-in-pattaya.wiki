# API: Log
## Description
For query history logs

## URL: /api/v1/logs

## Parameter 
```
userId (not required)
```

## METHOD: GET

### Response

Header
```
{
   "Content-Type": "application/json"
}
```

Body
```
// Success (status code: 200)

{
    "numberOfLogs": 10,
    "pageNumber": 0,
    "logsPerPage": 5,
    "logs":[
        "message": "Add Veeraphat",
        "adminId": "123",
        "adminUser": "up1",
        "object":{
            "action": "Add",
            "userId": "456",
            "name": "Veeraphat",
            "surname": "Amornsirikul",
            "idCard": "4920475930456",
            "postcode": "12430",
            "dateOfBirth": "11/10/1997",
            "position": "Junior Backend Developer",
            "startDate": "01/08/2020"
            "phoneNumber": "0953569497",
            "address": "Bangkok"
        }
        "timestamp": "2020-08-01T14:31:45.964Z"
        
    ]
}
```

xxxxxxxxxxx เว้นไว้ใส่ตาราง xxxxxxxxxxxxxxxxxxxxxxxxx

# API: Add employees
## Description
For add an employee

## URL: /api/v1/user

## METHOD: POST

### Request

Header
```
{
   "Content-Type": "application/json"
}
```

Body
```
// Success (status code: 200)

{
    "message": "Add Veeraphat",
    "adminId": "123",
    "adminUser": "up1",
    "object":{
        "action": "Add",
        "userId": "456",
        "name": "Veeraphat",
        "surname": "Amornsirikul",
        "idCard": "4920475930456",
        "postcode": "12430",
        "dateOfBirth": "11/10/1997",
        "position": "Junior Backend Developer",
        "startDate": "01/08/2020"
        "phoneNumber": "0953569497",
        "address": "Bangkok"
    }

    "timestamp": "2020-08-01T14:31:45.964Z"
}
```
### Response
Header
```
{
    "Content-Type": "application/json"
}
```
Body
```
// Success (status code: 201)
{
    "message": "{userId} user added"
}
```

xxxxxxxxxxxxxxxxxxxx ตาราง xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx


# API: Update employees
## Description
For update an employee

## URL: /api/v1/user

## METHOD: PUT

### Request

Header
```
{
   "Content-Type": "application/json"
}
```

Body
```
{
    "message": "Add Veeraphat",
    "adminId": "123",
    "adminUser": "up1",
    "object":{
        "action": "Add",
        "userId": "456",
        "name": "Veeraphat",
        "surname": "Amornsirikul",
        "idCard": "4920475930456",
        "postcode": "12430",
        "dateOfBirth": "11/10/1997",
        "position": "Junior Backend Developer",
        "startDate": "01/08/2020"
        "phoneNumber": "0953569497",
        "address": "Bangkok"
    }

    "timestamp": "2020-08-01T14:31:45.964Z"
}
```
### Response
Header
```
{
    "Content-Type": "application/json"
}
```
Body
```
// Success (status code: 200)
{
    "message": "{userId} user updated"
}
```

xxxxxxxxxxxxxxxxxxxx ตาราง xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx


# API: Delete employees
## Description
For delete an employee

## URL: /api/v1/user

## Parameter
```
userId
```

## METHOD: DELETE

### Response
Header
```
{
    "Content-Type": "application/json"
}
```
Body
```
// Success (status code: 200)
{
    "message": "{userId} user deleted"
}
```

xxxxxxxxxxxxxxxxxxxx ตาราง xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

