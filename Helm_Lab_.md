# Helm Lab 0

<p> In this section of the lab, we'll discuss about helm plugins. And briefly would be taking consideration of S3 and Diff plugin. </p>

**To get going, let's take a brief look at a Helm chart.**

## Introduction about Helm Plugin

Helm plugins are add-on tools that integrate seamlessly with Helm. They provide a way to extend the core feature set of Helm.

Helm plugins have the following features:

* They can be added and removed from a Helm installation without impacting the core Helm tool.
* They can be written in any programming language.
* They integrate with Helm, and will show up in ```helm help``` and other places.

## Installing a Plugin
```bash
$ helm plugin
 install <path|url>
```
**OR**

If you have a plugin tar distribution, simply untar the plugin into the $HELM_PLUGINS directory. You can also install tarball plugins directly from url by issuing helm plugin install ```https://domain/path/to/plugin.tar.gz```

## Time to start

## helm-s3

The Helm plugin that provides s3 protocol support. This allows you to have private Helm chart repositories hosted on Amazon S3

### Install

The installation itself is simple as:

```bash
helm plugin install https://github.com/hypnoglow/helm-s3.git <--version 0.10.0> # If required version flag can be used
```
To use the plugin, you do not need any special dependencies. Or the installer can download versioned release with prebuilt binary from [github releases.](https://github.com/hypnoglow/helm-s3/releases)