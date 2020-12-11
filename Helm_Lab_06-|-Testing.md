# Helm_Lab_06

In this section of the lab, we'll discuss about chart tests.

**To get going, let's take a quick look at Chart Tests.**

<p> A chart contains a number of Kubernetes resources and components that work together. As a chart author, you may want to write some tests that validate that your chart works as expected when it is installed. These tests also help the chart consumer understand what your chart is supposed to do. </p>

A test in a helm chart lives under the ```templates/``` directory and is a job definition that specifies a container with a given command to run. The container should exit successfully (exit 0) for a test to be considered a success. The job definition must contain the helm test hook annotation: ```helm.sh/hook: test```.

Example tests:

```bash
* Validate that your configuration from the values.yaml file was properly injected.
    * Make sure your username and password work correctly
    * Make sure your labels, container image, tag work correctly

* Assert that your services are up and correctly load balancing
* etc.
```
Here is an example of a helm test pod definition in the bitnami wordpress chart. If you download a copy of the chart, you can look at the files locally:

```bash
$ helm repo add bitnami https://charts.bitnami.com/bitnami

$ helm pull bitnami/wordpress
```
In wordpress/templates/tests/test-mariadb-connection.yaml, add below content to try test:-

```bash
{{- if .Values.mariadb.enabled }}
apiVersion: v1
kind: Pod
metadata:
  name: "{{ .Release.Name }}-credentials-test"
  annotations:
    "helm.sh/hook": test
spec:
  containers:
    - name: {{ .Release.Name }}-credentials-test
      image: {{ template "wordpress.image" . }}
      imagePullPolicy: {{ .Values.image.pullPolicy | quote }}
      {{- if .Values.securityContext.enabled }}
      securityContext:
        runAsUser: {{ .Values.securityContext.runAsUser }}
      {{- end }}
      env:
        - name: MARIADB_HOST
          value: {{ template "mariadb.fullname" . }}
        - name: MARIADB_PORT
          value: "3306"
        - name: WORDPRESS_DATABASE_NAME
          value: {{ default "" .Values.mariadb.db.name | quote }}
        - name: WORDPRESS_DATABASE_USER
          value: {{ default "" .Values.mariadb.db.user | quote }}
        - name: WORDPRESS_DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: {{ template "mariadb.fullname" . }}
              key: mariadb-password
      command:
        - /bin/bash
        - -ec
        - |
          mysql --host=$MARIADB_HOST --port=$MARIADB_PORT --user=$WORDPRESS_DATABASE_USER --password=$WORDPRESS_DATABASE_PASSWORD
  restartPolicy: Never
{{- end }}
```
To run:-

```bash
$ helm install my-app wordpress


$ helm test my-app  # Note Application will take time to get deployed , so wait for a minute for a successful test output. 

Pod my-app-credentials-test pending
Pod my-app-credentials-test succeeded
NAME: my-app
LAST DEPLOYED: Fri Dec 11 05:51:42 2020
NAMESPACE: ethanhunt
STATUS: deployed
REVISION: 1
TEST SUITE:     my-app-credentials-test
Last Started:   Fri Dec 11 05:53:29 2020
Last Completed: Fri Dec 11 05:53:31 2020
Phase:          Succeeded
NOTES:
** Please be patient while the chart is being deployed **

Your WordPress site can be accessed through the following DNS name from within your cluster:

    my-app-wordpress.ethanhunt.svc.cluster.local (port 80)

```

**Notes**

* You can define as many tests as you would like in a single yaml file or spread across several yaml files in the ```templates/tests``` directory.

**Keep Testing !!**