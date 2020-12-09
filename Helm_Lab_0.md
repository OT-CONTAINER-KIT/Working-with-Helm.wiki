# Helm_Lab_0

## Deploying app on Kubernetes

**Before starting, let's take a quick look**

<p> You can create and manage a Deployment by using the Kubernetes command line interface, ```Kubectl```. **Kubectl** uses the Kubernetes API to interact with the cluster. In this module, you'll learn the most common Kubectl commands needed to create Deployments that run your applications on a Kubernetes cluster. </p>

OK, so now that we’ve got the basics out of the way, let’s look at putting this to use. We’re going to first create a first Pod of MySql, then a Deployment, using YAML.

## Creating the MySql Pod YAML file

* ```Step 1:``` Create file mysql.yaml 
```bash
Here we creating MySql pod as a micro service keeping environment variable of database as: 

* MYSQL_ROOT_PASSWORD:password
* MYSQL_USER:root
* MYSQL_DATABASE:employeedb
```
       

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: mysql
  name: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:5.7.30
        ports:
        - containerPort: 3306
          name: mysql
          protocol: TCP
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: password
        - name: MYSQL_USER
          value: root
        - name: MYSQL_DATABASE
          value: employeedb
```
* ```Step 2:``` Now applying the pod using YAML file

```bash
$ kubectl apply -f mysql.yaml
deployment.apps/mysql created
```
* ```Step 3:``` Verify the pod is up and running

```bash
$ kubectl get pods

NAME                     READY   STATUS    RESTARTS   AGE
mysql-68cdc487d5-d2w9l   1/1     Running   0          28s
``` 





