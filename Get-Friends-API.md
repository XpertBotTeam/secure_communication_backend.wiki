# GET /api/getFriends

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/getFriends`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `name` | string | The name of the friend |
> | `email` | string | The email of the friend  |
> | `id` | string | The id of the friend  |

## Example
```
GET https://scmp.xpertbotacademy.online/api/getFriends
```
```json
{
    "friends": [
        {
            "name": "Daniella",
            "email": "daniella@gmail.com",
            "id": 2
        }
    ]
}

```