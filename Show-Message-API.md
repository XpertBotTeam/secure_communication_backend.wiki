# GET /api/showMessage/{$recipientId}

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `https://scmp.xpertbotacademy.online`
> 
> **Path**: `/api/showMessage/{$recipientId}`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `Content` | string | The message sent |
> | `Status` | string | The status of the message  |
> | `Timestamp` | string | The time when the message was sent  |
> | `SenderID` | string | The id of the sender  |
> | `RecipientID` | string | The id of the recipient |

## Example
```
GET https://scmp.xpertbotacademy.online/api/showMessage/{$recipientId}
```
```json
[
    {
        "MessageID": 8,
        "Content": "Hello, Pusher!",
        "Status": "Delivered",
        "Timestamp": "2023-09-24 15:58:31",
        "SenderID": 2,
        "RecipientID": 1,
        "created_at": "2023-09-24T15:58:31.000000Z",
        "updated_at": "2023-09-24T15:58:31.000000Z",
        "deleted_at": null
    },
    {
        "MessageID": 9,
        "Content": "hellooooo",
        "Status": "Delivered",
        "Timestamp": "2023-10-04 17:35:26",
        "SenderID": 1,
        "RecipientID": 2,
        "created_at": "2023-10-04T17:35:26.000000Z",
        "updated_at": "2023-10-04T17:35:26.000000Z",
        "deleted_at": null
    }
]

```