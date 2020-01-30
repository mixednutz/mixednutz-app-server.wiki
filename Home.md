Welcome to the mixednutz-app-server wiki!


Deployment Notes:

Install Kubernetes Cluster

Create namespace:
`kubectl create namespace mixednutz`

Create dockerhib secret:
```
kubectl create secret docker-registry dockerhub \
  --docker-username=$USERNAME \
  --docker-password=$PW \
  --docker-email=deprecated@deprecated.com
```
Add secret to service account:
```
kubectl patch serviceaccount default \
  -p "{\"imagePullSecrets\": [{\"name\": \"dockerhub\"}]}"
```

Deploy image:

Create deployment.yaml:
```
kubectl create deployment -n mixednutz mixednutz \
--image=apfesta/mixednutz-app-server:2.0.0-SNAPSHOT \
--dry-run -o=yaml > deployment.yaml
kubectl create service clusterip -n mixednutz mixednutz \
--tcp=8080:8080 
--dry-run -o=yaml >> deployment.yaml
```
Add pull secret to deployment.yaml
```
...
    spec:
      containers:
      - image: apfesta/mixednutz-app-server:2.0.0-SNAPSHOT
        name: mixednutz-app-server
        resources: {}
      imagePullSecrets:
      - name: dockerhub
```
Deploy
```
kubectl apply -f deployment.yaml
```

Create DB Confg

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-config
  namespace: mixednutz
  labels:
    app: postgres
data:
  POSTGRES_DB: postgresdb
  POSTGRES_USER: postgresadmin
  POSTGRES_PASSWORD: admin123
```