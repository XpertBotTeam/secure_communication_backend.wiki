# POST /api/rejectFriendRequest

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/rejectFriendRequest`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `friend_email` | string | The email of the user we want to reject the request from |

## Example
```
POST https://scmp.xpertbotacademy.online/api/rejectFriendRequest
```
```json
{
    "friend_email" : "gabriella@gmail.com"
}
```