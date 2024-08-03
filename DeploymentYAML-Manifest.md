```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: bitroid-dev
  name: fastapi-webhook-receiver
  annotations: {}
spec:
  selector:
    matchLabels:
      app: fastapi-webhook-receiver
  replicas: 1
  template:
    metadata:
      labels:
        app: fastapi-webhook-receiver
    spec:
      containers:
        - name: container
          image: 'quay.io/hemanth22/fastapi-webhook-receiver:releasev1'
          ports:
            - containerPort: 8000
              protocol: TCP
          env: []
      imagePullSecrets: []
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
  paused: false
```