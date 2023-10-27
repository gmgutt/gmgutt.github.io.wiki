`TimeNextVisible` shows as ~30 seconds after being popped off the queue.  After the `TimeNextVisible` passes, a subsequent pop of messages off the queue will pick up again.

Built-in Logic App trigger does **not** offer configuration for Next Visible Time (https://learn.microsoft.com/en-us/azure/logic-apps/connectors/built-in/reference/azurequeues/#when-messages-are-available-in-a-queue).

Managed trigger **has** configuration for Visibility Timeout (https://learn.microsoft.com/en-us/connectors/azurequeues/#when-there-are-messages-in-a-queue-(v2)).  It is available as an "Advanced" parameter:

![image](https://github.com/gmgutt/gmgutt.github.io/assets/76543240/0e74a42c-5d99-4083-bd08-6e0a52457573)

```json
// Headers
{
  "Cache-Control": "no-cache",
  "x-ms-version": "2020-04-08",
  "x-ms-connection-parameter-set-name": "keyBasedAuth",
  "Timing-Allow-Origin": "*",
  "x-ms-apihub-cached-response": "true",
  "x-ms-apihub-obo": "false",
  "Retry-After": "0",
  "Date": **"Fri, 27 Oct 2023 17:51:03 GMT"**,
  "Content-Length": "1246",
  "Content-Type": "application/json"
}
// Body
{
  "version": "1.0",
  "encoding": "utf-8",
  "QueueMessagesList": {
    "QueueMessage": [
      {
        "MessageId": "76b4390e...",
        "InsertionTime": "Fri, 27 Oct 2023 17:50:41 GMT",
        "ExpirationTime": "Fri, 03 Nov 2023 17:50:41 GMT",
        "PopReceipt": "...",
        "TimeNextVisible": **"Fri, 27 Oct 2023 17:51:34 GMT"**,
        "DequeueCount": "1",
        "MessageText": "..."
      },
      {
        "MessageId": "37713c0e...",
        "InsertionTime": "Fri, 27 Oct 2023 17:50:41 GMT",
        "ExpirationTime": "Fri, 03 Nov 2023 17:50:41 GMT",
        "PopReceipt": "...",
        "TimeNextVisible": **"Fri, 27 Oct 2023 17:51:34 GMT"**,
        "DequeueCount": "1",
        "MessageText": "..."
      },
      {
        "MessageId": "4f05387d...",
        "InsertionTime": "Fri, 27 Oct 2023 17:50:41 GMT",
        "ExpirationTime": "Fri, 03 Nov 2023 17:50:41 GMT",
        "PopReceipt": "...",
        "TimeNextVisible": **"Fri, 27 Oct 2023 17:51:34 GMT"**,
        "DequeueCount": "1",
        "MessageText": "..."
      }
    ]
  }
}
```