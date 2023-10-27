`TimeNextVisible` shows as ~30 seconds after being popped off the queue.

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