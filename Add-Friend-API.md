# POST /api/addFriend

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/addFriend`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `friend_email` | string | The email of the friend we want to send a request to |

## Example
```
POST https://scmp.xpertbotacademy.online/api/addFriend
```
```json
{
    "friend_email" : "daniella@gmail.com"
}
```