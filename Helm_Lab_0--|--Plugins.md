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
$ helm plugin install <path|url>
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

## Note on AWS authentication

Because this plugin assumes private access to S3, you need to provide valid AWS credentials. You can do this in the same manner as for AWS CLI tool.

So, if you want to use the plugin and you are already using AWS CLI - you are good to go, no additional configuration required.

To minimize security issues, remember to configure your IAM user policies properly. As an example, a setup can provide only read access for users, and write access for a CI that builds and pushes charts to your repository.

**Example Read Only IAM policy**

```bash
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::bucket-name",
                "arn:aws:s3:::bucket-name/*"
            ]
        }
    ]
}
```

**Example Read and Write IAM policy**

```bash
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "files",
            "Effect": "Allow",
            "Action": [
                "s3:PutObjectAcl",
                "s3:PutObject",
                "s3:GetObjectAcl",
                "s3:GetObject",
                "s3:DeleteObject"
            ],
            "Resource": [
                "arn:aws:s3:::bucket-name/repository-name/*",
                "arn:aws:s3:::bucket-name/repository-name"
            ]
        },
        {
            "Sid": "bucket",
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::bucket-name"
        }
    ]
}
```

## Helm version mode

The plugin is able to detect if you are using Helm v2 or v3 automatically. If, for some reason, the plugin does not detect Helm version properly, you can set HELM_S3_MODE environment variable to value 2 or 3 to force the mode.

Example:

```bash
# We have Helm version 3:
$ helm version --short
v3.0.0+ge29ce2a

# For some reason, the plugin detects Helm version badly:
$ helm s3 version --mode
helm-s3 plugin version: 0.10.0
Helm version mode: v3

# Force the plugin to operate in v3 mode:
$ HELM_S3_MODE=3 helm s3 version --mode
helm-s3 plugin version: 0.10.0
Helm version mode: v3
```
## Prerequisites

* AWS CLI [guide](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html#cliv2-linux-install)

* S3 Bucket

## Initialize 

To create a new repository, use init:

```bash
$ helm s3 init s3://bucket-name/charts
```

This command generates an empty index.yaml and uploads it to the S3 bucket under /charts .

To work with this repo by it's name, first you need to add it using native helm command:
```bash
$ helm repo add <team_repo_name> s3://bucket-name/charts
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/19.PNG">
</p>
List repo added:-
```bash
$ helm repo list

NAME            URL
ethanhunt       s3://helmbucket69/charts/
```
Check any chart is present in the repo intialized:-
```bash
$ helm search repo <team_repo_name>
No results found
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/20.PNG">
</p>

## Push

Now you can push your own chart to this repo:

```bash
$ helm s3 push mysql-1.6.9.tgz <team_repo_name>
```

On push, both remote and local repo indexes are automatically updated (that means you don't need to run ```helm repo update```).

Your pushed chart is available:

```bash
$ helm search repo <team_repo_name>

NAME            CHART VERSION   APP VERSION     DESCRIPTION
ethanhunt/mysql 1.6.9           5.7.30          DEPRECATED - Fast, reliable, scalable, and easy...
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/21.PNG">
</p>

<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/22.PNG">
</p>
However, in some cases you want to replace existing chart version. To do so, add --force flag to a push command:

```bash
helm s3 push --force mysql-1.6.9.tgz <taem_repo_name>
```
## Delete

To delete specific chart version from the repository:

```bash
$ helm s3 delete mysql-1.6.9.tgz <team_repo_name>
```
As always, both remote and local repo indexes updated automatically.

The chart is deleted from the repo:

```bash
$ helm search repo <team_name>/mysql.yaml
No results found
```

## Uninstall

```bash
$ helm plugin remove s3
```


