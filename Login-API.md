# POST /api/login

## Request
> **Authenticated**: No
> 
> **Method**: `POST`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/login`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `email` | string | The email of the user that wants to register  |
> | `password` | string | The password of the user that wants to register  |

## Example
```
POST https://scmp.xpertbotacademy.online/api/login
```
```json
{
    "email" : "gabriella@gmail.com",
    "password" : "1234567"
}
```