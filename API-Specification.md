## API: Log
### Description

For query history logs

### URL: /api/v1/logs

### Parameter 
```
userId (not required)
```

### METHOD: GET

#### Response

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
| Name         | Type   | Description                      |
|--------------|--------|----------------------------------|
| numberOfLogs | int    | Total number of logs in database |
| pageNumber   | int    | Current page number              |
| logsPerPage  | int    | Maximum log items per page       |
| logs         | list   | Logs information                 |
| message      | string | Commit message                   |
| adminId      | string | Id of the admin                  |
| adminUser    | string | Username of the admin            |
| object       | object | Employee details                 |
| action       | string | Action to the user               |
| userId       | string | Id of the user                   |
| name         | string | First name                       |
| surname      | string | Last name                        |
| idCard       | string | Identification card number       |
| postcode     | string | Postal code or Zip code          |
| dateOfBirth  | string | Date of Birth                    |
| position     | string | Job position                     |
| startDate    | string | First day of work                |
| phoneNumber  | string | Phone number                     |
| address      | string | Current address/ Home address    |
| timestamp    | string | Timestamp                        |

## API: Add employees
### Description
For add an employee

### URL: /api/v1/user

### METHOD: POST

#### Request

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
| Name         | Type   | Description                      |
|--------------|--------|----------------------------------|
| message      | string | Commit message                   |
| adminId      | string | Id of the admin                  |
| adminUser    | string | Username of the admin            |
| object       | object | Employee details                 |
| action       | string | Action to the user               |
| userId       | string | Id of the user                   |
| name         | string | First name                       |
| surname      | string | Last name                        |
| idCard       | string | Identification card number       |
| postcode     | string | Postal code or Zip code          |
| dateOfBirth  | string | Date of Birth                    |
| position     | string | Job position                     |
| startDate    | string | First day of work                |
| phoneNumber  | string | Phone number                     |
| address      | string | Current address/ Home address    |
| timestamp    | string | Timestamp                        |

#### Response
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
| Name         | Type   | Description                      |
|--------------|--------|----------------------------------|
| message      | string | Response message                 |

## API: Update employees
### Description
For update an employee

### URL: /api/v1/user

### METHOD: PUT

#### Request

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
| Name         | Type   | Description                      |
|--------------|--------|----------------------------------|
| message      | string | Commit message                   |
| adminId      | string | Id of the admin                  |
| adminUser    | string | Username of the admin            |
| object       | object | Employee details                 |
| action       | string | Action to the user               |
| userId       | string | Id of the user                   |
| name         | string | First name                       |
| surname      | string | Last name                        |
| idCard       | string | Identification card number       |
| postcode     | string | Postal code or Zip code          |
| dateOfBirth  | string | Date of Birth                    |
| position     | string | Job position                     |
| startDate    | string | First day of work                |
| phoneNumber  | string | Phone number                     |
| address      | string | Current address/ Home address    |
| timestamp    | string | Timestamp                        |

#### Response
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
| Name         | Type   | Description                      |
|--------------|--------|----------------------------------|
| message      | string | Response message                 |

## API: Delete employees
### Description
For delete an employee

### URL: /api/v1/user

### Parameter
```
userId
```

### METHOD: DELETE

#### Request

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
| Name         | Type   | Description                      |
|--------------|--------|----------------------------------|
| message      | string | Commit message                   |
| adminId      | string | Id of the admin                  |
| adminUser    | string | Username of the admin            |
| object       | object | Employee details                 |
| action       | string | Action to the user               |
| userId       | string | Id of the user                   |
| name         | string | First name                       |
| surname      | string | Last name                        |
| idCard       | string | Identification card number       |
| postcode     | string | Postal code or Zip code          |
| dateOfBirth  | string | Date of Birth                    |
| position     | string | Job position                     |
| startDate    | string | First day of work                |
| phoneNumber  | string | Phone number                     |
| address      | string | Current address/ Home address    |
| timestamp    | string | Timestamp                        |

#### Response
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
| Name         | Type   | Description                      |
|--------------|--------|----------------------------------|
| message      | string | Response message                 |


