# GET /api/getFriendRequests

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/getFriendRequests`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `name` | string | The name of the requested friend |
> | `email` | string | The email of the requested friend  |

## Example
```
GET https://scmp.xpertbotacademy.online/api/getFriendRequests
```
```json
{
    "friend_requests": [
        {
            "name": "gabriella",
            "email": "gabriella@gmail.com"
        }
    ]
}
```