# Helm Lab 02

<p> In this section of the lab, we'll create a chart and then add a first template. The chart we created here will be used throughout the rest of the lab. </p>

To get going, let's take a brief look at a Helm chart.

## Charts

Helm uses a packaging format called charts. A chart is a collection of files that describe a related set of Kubernetes resources. A single chart might be used to deploy something simple, like a nginx pod, or something complex, like a full web app stack with HTTP servers, databases, caches, and so on.

If you want to download and look at the files for a published chart, without installing it, you can do so with **helm pull chartrepo/chartname**

Helm charts are structured like this, to get more check [Charts Guide.](https://helm.sh/docs/topics/charts/)

```bash
mychart/
  Chart.yaml
  values.yaml
  charts/
  templates/
  ...
```

The ```templates/``` directory is for template files. When Helm evaluates a chart, it will send all of the files in the ```templates/``` directory through the template rendering engine. It then collects the results of those templates and sends them on to Kubernetes.

The ```values.yaml``` file is also important to templates. This file contains the default values for a chart. These values may be overridden by users during ```helm install``` or ```helm upgrade```

The ```Chart.yaml``` file contains a description of the chart. 