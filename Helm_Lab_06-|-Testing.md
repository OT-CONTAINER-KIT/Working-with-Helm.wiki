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
**For our chart, In gowebapp/templates/tests/test-connection.yaml, update with below content to try:**

```bash

```

To run:-

```bash
$ helm upgrade goweb-app gowebapp


$ helm test goweb-app
```