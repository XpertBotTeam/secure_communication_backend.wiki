# POST /api/publishToChannel

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/publishToChannel`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `receiver_email` | string | The email of the one receiving the message |
> | `event_name` | string | The event name  |
> | `sender_email` | string | The email of the sender  |
> | `message` | string | The message to be sent  |

## Example
```
POST https://scmp.xpertbotacademy.online/api/publishToChannel
```
```json
{
   "receiver_email" : "receiverEmail",
   "event_name" : "eventName",
   "sender_email" : "senderEmail",
   "message" : "messageText"
}
```