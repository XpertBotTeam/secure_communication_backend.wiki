# POST /api/rememberMe

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/rememberMe`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `access_token` | string | token to be remembered (default set null in response but gets saved for 30 days) |

## Example
```
POST https://scmp.xpertbotacademy.online/api/rememberMe
```
```json
{
    "access_token": null
}
```