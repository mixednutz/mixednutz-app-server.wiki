Welcome to the mixednutz-app-server wiki!


Deployment Notes:

Install Kubernetes Cluster

Create namespace:
`kubectl create namespace mixednutz`

Create dockerhub secret:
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

Create DB Confg:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-config
  namespace: mixednutz
  labels:
    app: mixednutz-db
data:
  MYSQL_ROOT_PASSWORD: admin123
  MYSQL_DATABASE: mixednutzdb
  MYSQL_USER: mixednutz_mysql_admin
  MYSQL_PASSWORD: mixednutz123
```

Create DB Storage:
```
kind: PersistentVolume
apiVersion: v1
metadata:
  name: mixednutz-pv-volume
  namespace: mixednutz
  labels:
    type: local
    app: mixednutz-db
spec:
  storageClassName: manual
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteMany
  hostPath:
    path: "/mnt/data"
---
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: mixednutz-pv-claim
  namespace: mixednutz
  labels:
    app: mixednutz-db
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 5Gi
```

Create DB Deployment
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mariadb
  namespace: mixednutz
  labels:
    app: mixednutz-db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mixednutz-db
  template:
    metadata:
      labels:
        app: mixednutz-db
    spec:
      containers:
        - name: mariadb
          image: mariadb:10.4
          imagePullPolicy: "IfNotPresent"
          envFrom:
            - configMapRef:
                name: mysql-config
          volumeMounts:
            - mountPath: /var/lib/mysql
              name: mixednutzdb-vol
      volumes:
        - name: mixednutzdb-vol
          persistentVolumeClaim:
            claimName: mixednutz-pv-claim
```
