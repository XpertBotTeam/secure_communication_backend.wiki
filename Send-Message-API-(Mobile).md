# POST /api/sendMessage/{$recipientId}

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/sendMessage/{$recipientId}`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `message` | string | The message to be sent |

## Example
```
POST https://scmp.xpertbotacademy.online/api/sendMessage/{$recipientId}
```
```json
{
    "message" : "Hello World!"
}
```