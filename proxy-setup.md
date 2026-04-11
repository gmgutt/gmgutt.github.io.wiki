```yaml
--
apiVersion: v1
kind: ConfigMap
metadata:
  name: haproxy-config
  namespace: my-namespace
data:
  # file-like keys
 haproxy.cfg: |
    defaults
      mode tcp
      timeout connect 5s
      timeout client 1m
      timeout server 1m
    frontend db_frontend
      bind *:3306  # Port to expose
      default_backend db_backend
    backend db_backend
      server db-1-host mysql-service.default.svc.cluster.local:3306 check
--
apiVersion: apps/v1
kind: Deployment
metadata:
  name: haproxy-db
  namespace: my-namespace
spec:
  replicas: 1
  selector:
    matchLabels:
      app: haproxy-db
  template:
    metadata:
      labels:
        app: haproxy-db
    spec:
      containers:
      - name: haproxy
        image: haproxy:2.8 # Use a specific stable version
        volumeMounts:
        - name: config-volume
          mountPath: /usr/local/etc/haproxy/haproxy.cfg
          subPath: haproxy.cfg
      volumes:
      - name: config-volume
        configMap:
          name: haproxy-config
--
apiVersion: v1
kind: Service
metadata:
  name: haproxy-db-svc
  namespace: my-namespace
spec:
  type: LoadBalancer
  ports:
  - port: 3306
    targetPort: 3306
  selector:
    app: haproxy-db
```