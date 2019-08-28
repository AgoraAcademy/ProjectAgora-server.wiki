## Notification_db.content

```TypeScript
if Notification_db.notificationType == "活动日程":
    type NotificationContent {
        startDateTime: string, //使用EWSFormat
        endDateTime: string, //使用EWSFormat
    }
```

## PushMessage_db.content

```TypeScript
if PushMessage.messageType == "Event":
    type MessageContent {
        title: string,
        description: string,
        timeInfo: string,
        tagInfo: string,
        operationInfo: {
            operationType: string,
            operationValue: string
        },
        logoInfo: {
            type: string,
            url: string
        }
    }
```
