# GET /api/messagedUsers

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/messagedUsers`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `UserID` | string | The id of the friend we messaged |
> | `name` | string | The name of the friend we messaged |
> | `email` | string | The email of the friend we messaged |

## Example
```
GET https://scmp.xpertbotacademy.online/api/messagedUsers
```
```json
[
    {
        "UserID": 2,
        "name": "Daniella",
        "email": "daniella@gmail.com"
    }
]

```