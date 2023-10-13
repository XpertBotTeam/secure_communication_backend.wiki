# POST /api/register

## Request
> **Authenticated**: No
> 
> **Method**: `POST`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/register`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `name` | string | The name of the user that wants to register |
> | `email` | string | The email of the user that wants to register  |
> | `password` | string | The password of the user that wants to register  |

## Example
```
POST https://scmp.xpertbotacademy.online/api/register
```
```json
{
    "name" : "gabriella",
    "email" : "gabriella@gmail.com",
    "password" : "1234567"
}
```