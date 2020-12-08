## Applications

```bash
* To use a publically available Helm Chart(V3)

* We will be installing MySQL
```
### Guide

* To install Helm : Run the followings to install tar.gz file, untar it and then move the documentation script to environment path so that application can be accessible system-wide.

```bash
$ wget https://get.helm.sh/helm-v3.0.0-linux-amd64.tar.gz

$ tar -xvzf helm-v3.0.0-linux-amd64.tar.gz

$ cd linux-amd64

$ mv helm /usr/bin/
```

* Add and Update Helm Repo where we can find out multiple local catalog of available helm charts


```bash
helm repo add stable https://charts.helm.sh/stable

helm repo update
```

* View information about your chart(MySql)

```bash
helm show chart stable/mysql
```

* To install chart

```bash
helm install <release-name> <repo>/<name>
Use : helm install mysql stable/mysql --namespace <name given to created namspaces>
```

* To List

```bash
helm list <this will list the deployed ones in default namespace>
helm list --namespace <name given to created namspaces>
```

* To show values

```bash
helm show values stable/mysql
```

* To upgrade

```bash
helm upgrade mysql stable/mysql --namespace <name given to created namspaces>
```

* To Uninstall

```bash
helm uninstall <release-name>
Use : helm uninstall mysql
```

