# POST /api/chat

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/chat`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `message` | string | The prompt to be given to the AI bot |

## Example
```
POST https://scmp.xpertbotacademy.online/api/chat
```
```json
{
    "message" : "Translate the following English text to French: 'Hello, how are you?'"
}
```