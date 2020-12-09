# Helm Lab 01

Here we will be : 

```bash
* Installing Helm

* And installing MySQL using Helm
```

## Before You Begin

### Prerequisites 

* Kubectl 

* Helm

### Installing Kubectl 

<p> Allows us to run commands against Kubernetes clusters to deploy applications, inspect and manage cluster resources, and view logs. </p>

We can follow the instructions from [Install and Set Up kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/). We'll install kubectl binary with curl:

* Download the latest release with the command:
```bash
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
```
* Make the kubectl binary executable.
```bash
$ chmod +x ./kubectl
```
* Move the binary in to your PATH.
```bash
$ sudo mv ./kubectl /usr/local/bin/kubectl
```
* Test to ensure the version you installed is up-to-date
```bash
$ kubectl version --client
Client Version: version.Info{Major:"1", Minor:"19", GitVersion:"v1.19.4", 
GitCommit:"d360454c9bcd1634cf4cc52d1867af5491dc9c5f", GitTreeState:"clean", 
BuildDate:"2020-11-11T13:17:17Z", GoVersion:"go1.15.2", Compiler:"gc", Platform:"linux/amd64"}
```
### Installing Helm

<p> Helm is a tool for managing Kubernetes charts. Charts are packages of pre-configured Kubernetes resources. </p>
Helm CLI can be installed either from source, or from pre-built binary releases. This guide shows how to install the Helm CLI using pre-built helm binary.

#### From the Binary Releases

<p> Every release of Helm provides binary releases for a variety of OSes. These binary versions can be manually downloaded and installed. </p>

* Download your [desired version](https://github.com/helm/helm/releases) , here we going with v3.0.0

* Download the release with the command
```bash
$ wget https://get.helm.sh/helm-v3.0.0-linux-amd64.tar.gz
```

* Unpack it  
```bash
$ tar -xvzf helm-v3.0.0-linux-amd64.tar.gz
```

* Find the helm binary in the unpacked directory, and move it to its desired destination
```bash
$ mv linux-amd64/helm /usr/local/bin/helm
```
* Test to ensure the version you installed is up-to-date
```bash
$ helm version
version.BuildInfo{Version:"v3.0.0", GitCommit:"e29ce2a54e96cd02ccfce88bee4f58bb6e2a28b6", GitTreeState:"clean", GoVersion:"go1.13.4"}
```

<p align="center">
<img height="300" img src="https://www.acesdv.org/wp-content/uploads/2018/06/Its-time..png">
</p>

## Create NameSpace

```bash
$ kubectl create namespace <Team Namespace>
```

## Set team namespace as default namespace
```
$ kubectl config set-context $(kubectl config current-context) --namespace=<team_name>; 
i.e kubectl config set-context $(kubectl config current-context) --namespace=ethanhunt 
```

## Initialize a Helm Chart Repository

**Step 1:** Once you have Helm ready, you can add a chart repository, you can choose your desired one from [artifacts hub.](https://artifacthub.io/) Here we are going with Stable Library 

```bash
$ helm repo add stable https://charts.helm.sh/stable
$ helm repo update  # Make sure we get the latest list of charts
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/12.PNG">
</p>


**Step 2:** Once this is added, you will be able to list the charts you can install
```bash
$ helm repo list

$ helm search repo stable
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/13.PNG">
</p>


## Install MySQL from publically available helm Chart

**We will go with mysql**

**Step 1:**  To install chart, install a chart using command
```bash
$ helm install mysql stable/mysql
```

**Step 2:** To List charts installed and Show values
```bash
$ helm list

$ helm show values stable/mysql 
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/14.PNG">
</p>

## Upgrading the chart

If you need to make a change with the values, or make another adjustment

```bash
$ helm upgrade mysql stable/mysql
```

## Uninstall a Release

To uninstall a release, use the helm uninstall command:
```bash
$ helm uninstall mysql 

$ helm list  # To check which we installed is removed. 
```



