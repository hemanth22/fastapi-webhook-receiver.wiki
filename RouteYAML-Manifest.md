```yaml
kind: Route
apiVersion: route.openshift.io/v1
metadata:
  name: fastapi-webhook-receiver
  namespace: bitroid-dev
  uid: 502ef3da-7014-463a-93e6-73030ac66060
  resourceVersion: '2580452261'
  creationTimestamp: '2024-08-03T03:15:24Z'
  annotations:
    openshift.io/host.generated: 'true'
  managedFields:
    - manager: Mozilla
      operation: Update
      apiVersion: route.openshift.io/v1
      time: '2024-08-03T03:15:24Z'
      fieldsType: FieldsV1
      fieldsV1:
        'f:spec':
          'f:path': {}
          'f:port':
            .: {}
            'f:targetPort': {}
          'f:tls':
            .: {}
            'f:termination': {}
          'f:to':
            'f:kind': {}
            'f:name': {}
            'f:weight': {}
          'f:wildcardPolicy': {}
    - manager: openshift-router
      operation: Update
      apiVersion: route.openshift.io/v1
      time: '2024-08-03T03:15:24Z'
      fieldsType: FieldsV1
      fieldsV1:
        'f:status':
          'f:ingress': {}
      subresource: status
spec:
  host: fastapi-webhook-receiver-bitroid-dev.apps.sandbox-m3.1530.p1.openshiftapps.com
  path: /
  to:
    kind: Service
    name: fastapi-webhook-receiver
    weight: 100
  port:
    targetPort: 8000
  tls:
    termination: edge
  wildcardPolicy: None
status:
  ingress:
    - host: fastapi-webhook-receiver-bitroid-dev.apps.sandbox-m3.1530.p1.openshiftapps.com
      routerName: default
      conditions:
        - type: Admitted
          status: 'True'
          lastTransitionTime: '2024-08-03T03:15:24Z'
      wildcardPolicy: None
      routerCanonicalHostname: router-default.apps.sandbox-m3.1530.p1.openshiftapps.com
```