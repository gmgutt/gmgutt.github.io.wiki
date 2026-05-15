```mermaid
flowchart LR

  subgraph me
   lb[load balancer]
   app{{App}}
   app1{{App}}
   app2{{App}}
   db[(DB)]
   redis[(redis)]
  end 

  cdn --> lb

  lb --> app
  lb --> app1
  lb --> app2

  app --> db
  app1 --> db
  app2 --> db

  api{{external service}}

  app --> api
  app1 --> api
  app2 --> api


  app --> redis
  app1 --> redis
  app2 --> redis
```

```mermaid
flowchart LR

  subgraph me
   wdb[(DB)]
   rdb1[(Read-only DB)]
   rdb2[(Read-only DB)]

   app{{app}}
   app1{{app}}

  end 

  rdb1 --> wdb
  rdb2 --> wdb

  app --> wdb
  app --> rdb1
  app1 --> wdb
  app1 --> rdb2

```

```mermaid
flowchart LR

  subgraph me
   wdb[(DB)]
   wdb1[(DB1)]
   wdb2[(DB2)]

   wdb --> wdb1
   wdb --> wdb2

   app{{app}}
   app1{{app}}

  end 

  app --> wdb
  app -.-> wdb1
  app -.-> wdb2
  app1 --> wdb
  app1 -.-> wdb1
  app1 -.-> wdb2


```