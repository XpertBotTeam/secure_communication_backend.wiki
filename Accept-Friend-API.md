# POST /api/acceptfriend

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/acceptFriend`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `friend_email` | string | The email of the friend that requested to be friends |

## Example
```
POST https://scmp.xpertbotacademy.online/api/acceptFriend
```
```json
{
    "friend_email" : "daniella@gmail.com"
}
```