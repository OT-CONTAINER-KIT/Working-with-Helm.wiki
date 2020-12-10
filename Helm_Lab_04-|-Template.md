#  Working-with-Helm
## Helm Lab 04
## Purpose
<p> The Purpose of this lab is to give the understanding of templating in helm </p>

### Preliminary
* Please work in a group
* We will let a fun service decide your team name: http://creativityforyou.com/combomaker.html
* Select a leader of your group, they will need a public Github account and generate a token
* The leader should provide a token to the administrator, via virtual chat, slack, or email
### Guide
* This is the sample values.yaml file from where we will be passing the data to the helm template

```yaml
containers:
  name: goweb-app
  image: opstreedevops/ot-go-webapp-master
  tag: "1.0-15"
```
## 01
* This is our template file which will fetch the data from values.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goweb-app
  lables:
    app.kubernetes.io/name: app
    app.kubernetes.io/instance: goweb-app
    app.kubernetes.io/version: "1.16.0"
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabeles:
      app.kubernetes.io/name: app
      app.kubernetes.io/instance: goweb-app
  template:
    metadata: 
      labels:
        app.kubernetes.io/name: app
        app.kubernetes.io/instance: goweb-app
  spec: 
    containers: 
    - name: {{ .Values.containers.name }}
      image: "{{ .Values.containers.image }}:{{ .Values.containers.tag }}"
```
* You can use helm template . to check the your template is working fine
## 02
* In the example we will giving Liveness Probe and ReadinessProbe data to be used in template
```yaml
containers:
  name: goweb-app
  image: opstreedevops/ot-go-webapp-master
  tag: "1.0-15"
  livenessProbe:
    http:
      healthCheck: /
      port: 8080
  readinessProbe:
    http:
      healthCheck: /
      port: 8080
```
* This is our template file which will fetch the data from values.yaml which includes container specifications livenessprobe and readinessprobe
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goweb-app
  lables:
    app.kubernetes.io/name: app
    app.kubernetes.io/instance: goweb-app
    app.kubernetes.io/version: "1.16.0"
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabeles:
      app.kubernetes.io/name: app
      app.kubernetes.io/instance: goweb-app
  template:
    metadata: 
      labels:
        app.kubernetes.io/name: app
        app.kubernetes.io/instance: goweb-app
  spec:
    containers: 
    - name: {{ .Values.containers.name }}
      image: "{{ .Values.containers.image }}:{{ .Values.containers.tag }}"
    livenessProbe:
      httpGet:
        path: {{ .Values.containers.livenessProbe.http.healthCheck }}
        port: {{ int .Values.containers.livenessProbe.http.port }}
    readinessProbe:
      httpGet:
        path: {{ .Values.containers.readinessProbe.http.healthCheck }}
        port: {{ .Values.containers.readinessProbe.http.port }}
```
* You can use helm template . to check the your template is working fine
## 03
* In the example we will giving labels in the values.yaml
```yaml
labels:
  app.kubernetes.io/name: app
  app.kubernetes.io/instance: goweb-app
  app.kubernetes.io/version: "1.16.0"
matchLabels:
  app.kubernetes.io/name: app
  app.kubernetes.io/instance: goweb-app
containers:
  name: goweb-app
  image: opstreedevops/ot-go-webapp-master
  tag: "1.0-15"
  livenessProbe:
    http:
      healthCheck: /
      port: 8080
  readinessProbe:
    http:
      healthCheck: /
      port: 8080
```
* This is our template file which will fetch the data from values.yaml which includes labels and the templates uses if condition if we the labels are present or not  
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goweb-app
  {{- if .Values.labels }}
  labels:
    {{- toYaml .Values.labels | nindent 4 }}
  {{- end }}
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      {{- toYaml .Values.matchLabels | nindent 6 }}
  template:
    metadata: 
      {{- if .Values.matchLabels }}
      labels:
        {{- toYaml .Values.matchLabels| nindent 8 }}
      {{- end }}
  spec: 
    containers: 
    - name: {{ .Values.containers.name }}
      image: "{{ .Values.containers.image }}:{{ .Values.containers.tag }}"
    livenessProbe:
      httpGet:
        path: {{ .Values.containers.livenessProbe.http.healthCheck }}
        port: {{ int .Values.containers.livenessProbe.http.port }}
    readinessProbe:
      httpGet:
        path: {{ .Values.containers.readinessProbe.http.healthCheck }}
        port: {{ .Values.containers.readinessProbe.http.port }}
```
* You can use helm template . to check the your template is working fine
## 04
* In this example we will be passing multiple ports in the container using loop
```yaml
labels:
  app.kubernetes.io/name: app
  app.kubernetes.io/instance: goweb-app
  app.kubernetes.io/version: "1.16.0"
matchLabels:
  app.kubernetes.io/name: app
  app.kubernetes.io/instance: goweb-app
containers:
  name: goweb-app
  image: opstreedevops/ot-go-webapp-master
  tag: "1.0-15"
  ports:
  - name: http
    containerPort: 80
    protocol: "TCP"
  env:
  - name: DB_URL
    value: goweb-app-mysql
  - name: DB_PORT
    value: "3306"
  - name: DB_USER
    value: "root"
  - name: DB_PASSWORD
    value: password
  - name: REDIS_HOST
    value: "goweb-app-redis-headless"
  - name: REDIS_PORT
    value: "6379"
  livenessProbe:
    http:
      healthCheck: /
      port: 8080
  readinessProbe:
    http:
      healthCheck: /
      port: 8080
```
*  This is our template file which will fetch the data from values.yaml we use loop to get the data from environments
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goweb-app
  {{- if .Values.labels }}
  labels:
    {{- toYaml .Values.labels | nindent 4 }}
  {{- end }}
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      {{- toYaml .Values.matchLabels | nindent 6 }}
  template:
    metadata: 
      {{- if .Values.matchLabels }}
      labels:
        {{- toYaml .Values.matchLabels| nindent 8 }}
      {{- end }}
  spec: 
    containers: 
    - name: {{ .Values.containers.name }}
      image: "{{ .Values.containers.image }}:{{ .Values.containers.tag }}"
      ports:
      - name: {{ .Values.containers.ports.name }}
        containerPort: {{ int .Values.containers.ports.containerPort }}
        protocol: {{ .Values.containers.ports.protocol}}
      env:
      {{- range $env := .Values.containers.env }}
      - name: {{ $env.name }}
        value: {{ $env.value}}
      {{- end }}
    livenessProbe:
      httpGet:
        path: {{ .Values.containers.livenessProbe.http.healthCheck }}
        port: {{ int .Values.containers.livenessProbe.http.port }}
    readinessProbe:
      httpGet:
        path: {{ .Values.containers.readinessProbe.http.healthCheck }}
        port: {{ .Values.containers.readinessProbe.http.port }}
```
* You can use helm template . to check the your template is working fine
## 05
```yaml
labels:
  app.kubernetes.io/name: app
  app.kubernetes.io/instance: goweb-app
  app.kubernetes.io/version: "1.16.0"
matchLabels:
  app.kubernetes.io/name: app
  app.kubernetes.io/instance: goweb-app
containers:
  name: goweb-app
  image: opstreedevops/ot-go-webapp-master
  tag: "1.0-15"
  ports:
    name: http
    containerPort: 80
    protocol: "TCP"
  env:
  - name: DB_URL
    value: goweb-app-mysql
  - name: DB_PORT
    value: "3306"
  - name: DB_USER
    value: "root"
  - name: DB_PASSWORD
    value: password
  - name: REDIS_HOST
    value: "goweb-app-redis-headless"
  - name: REDIS_PORT
    value: "6379"
  livenessProbe:
    http:
      healthCheck: /
      port: 8080
```
* This template we will be using if elseif function
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goweb-app
  {{- if .Values.labels }}
  labels:
    {{- toYaml .Values.labels | nindent 4 }}
  {{- end }}
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      {{- toYaml .Values.matchLabels | nindent 6 }}
  template:
    metadata: 
      {{- if .Values.matchLabels }}
      labels:
        {{- toYaml .Values.matchLabels| nindent 8 }}
      {{- end }}
  spec: 
    containers: 
    - name: {{ .Values.containers.name }}
      image: "{{ .Values.containers.image }}:{{ .Values.containers.tag }}"
      ports:
      - name: {{ .Values.containers.ports.name }}
        containerPort: {{ int .Values.containers.ports.containerPort }}
        protocol: {{ .Values.containers.ports.protocol}}
      env:
      {{- range $env := .Values.containers.env }}
      - name: {{ $env.name }}
        value: {{ $env.value}}
      {{- end }}
      {{ if .Values.containers.livenessProbe }}
      livenessProbe:
        httpGet:
          path: {{ .Values.containers.livenessProbe.http.healthCheck }}
          port: {{ int .Values.containers.livenessProbe.http.port }}
      {{ else if .Values.containers.readinessProbe }}
      readinessProbe:
        httpGet:
          path: {{ .Values.containers.readinessProbe.http.healthCheck }}
          port: {{ .Values.containers.readinessProbe.http.port }}
      {{ end }}
```
* You can use the helm template. to check your template is working fine
