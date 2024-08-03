```yaml
apiVersion: v1
kind: Service
metadata:
  name: fastapi-webhook-receiver
  namespace: bitroid-dev
spec:
  selector:
    app: fastapi-webhook-receiver
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 8000
```