## Helm_Lab_03 | Dependencies

### Context
- Deploy an application which is the combination of 1 MS, 1 Database(MySQL) and 1 Caching Engine(Redis)
- gowebapp will be dependent on MySQL and Redis Helm chart

### Creating dependencies in Helm chart

Update the Charts.yaml file in gowebapp/ folder

```yaml
apiVersion: v2
name: gowebapp
description: A Helm chart for GoWebApp
type: application
version: 0.1.0
appVersion: 1.16.0
dependencies:
- name: mysql
  version: "1.6.9"
  repository: "https://charts.helm.sh/stable"
- name: redis
  version: "10.5.7"
  repository: "https://charts.helm.sh/stable"
```

List dependencies by:-

```shell
helm dependency list
```

Download dependencies by:-

```shell
helm dependency update
```

![](https://github.com/OT-CONTAINER-KIT/Working-with-Helm/raw/main/screenshots/chart-download.png)

### Update values file

Update the values file inside gowebapp/ folder and add this section

```yaml
mysql:
  mysqlDatabase: employeedb
  mysqlRootPassword: password
  persistence:
    enabled: false

redis:
  usePassword: false
  cluster:
    enabled: false
  master:
    persistence:
      enabled: false
```

### Updating Deployment file for OT Go WebApp

- gowebapp/templates/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goweb-app
  labels:
    app.kubernetes.io/name: app
    app.kubernetes.io/instance: goweb-app
    app.kubernetes.io/version: "1.16.0"
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: app
      app.kubernetes.io/instance: goweb-app
  template:
    metadata:
      labels:
        app.kubernetes.io/name: app
        app.kubernetes.io/instance: goweb-app
    spec:
      containers:
        - name: goweb-app
          image: "opstreedevops/ot-go-webapp-master:1.0-15"
          imagePullPolicy: IfNotPresent
          ports:
          - name: http
            containerPort: 8080
            protocol: TCP
          env:
          - name: DB_URL
            value: gowebapp-mysql
          - name: DB_PORT
            value: "3306"
          - name: DB_USER
            value: "root"
          - name: DB_PASSWORD
            value: password
          - name: REDIS_HOST
            value: "gowebapp-redis-headless"
          - name: REDIS_PORT
            value: "6379"
```

Once the deployment is updated, upgrade the deployment

```shell
helm upgrade gowebapp ./gowebapp/ --namespace <your_team_namespace>
```

Verify it

```shell
helm ls --namespace <your_team_namespace>
```
