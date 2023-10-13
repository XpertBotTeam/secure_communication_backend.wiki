# POST /api/setToken

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/setToken`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `new_token` | string | The token for the device that will be set by the Firebase Cloud Messaging |

## Example
```
POST https://scmp.xpertbotacademy.online/api/setToken
```
```json
{
    "new_token" : "token123445567788"
}
```