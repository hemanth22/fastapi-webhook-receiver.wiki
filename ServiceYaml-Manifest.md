```yaml
kind: Service
apiVersion: v1
metadata:
  name: fastapi-webhook-receiver-bitroid
  namespace: bitroid-dev
  uid: bcdffb5f-5c03-44cc-87d2-c1a200f3e244
  resourceVersion: '2580432952'
  creationTimestamp: '2024-08-03T03:07:14Z'
  managedFields:
    - manager: Mozilla
      operation: Update
      apiVersion: v1
      time: '2024-08-03T03:07:14Z'
      fieldsType: FieldsV1
      fieldsV1:
        'f:spec':
          'f:internalTrafficPolicy': {}
          'f:ports':
            .: {}
            'k:{"port":8000,"protocol":"TCP"}':
              .: {}
              'f:port': {}
              'f:protocol': {}
              'f:targetPort': {}
          'f:selector': {}
          'f:sessionAffinity': {}
          'f:type': {}
spec:
  clusterIP: 172.30.36.255
  ipFamilies:
    - IPv4
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 8000
  internalTrafficPolicy: Cluster
  clusterIPs:
    - 172.30.36.255
  type: ClusterIP
  ipFamilyPolicy: SingleStack
  sessionAffinity: None
  selector:
    app: fastapi-webhook-receiver-bitroid
status:
  loadBalancer: {}
```