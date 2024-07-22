## What is this guide?

This guide demonstrates a way to quickly load some test data into an Elasticsearch or OpenSearch source cluster using AWS Glue and the AWS Open Dataset library.  In it, we'll walk through how to index bitcoin transaction data on the source cluster.

## 1. Create your source cluster

Create your source cluster however you'd like, with a couple caveats:
* We're going to use basic auth (username/pass) to provide access control for the cluster.  In this example we'll be using Elasticsearch 7.10 as our source cluster but it is expected that earlier versions of Elasticsearch as well as OpenSearch 1.X and 2.X should work as well.
* The source cluster needs to be in a VPC you control and have access to in order for AWS Glue to send data to it

## 2. Create the access secret using Secret Manager

We need to create a Secret that will provide AWS Glue access to the source cluster's basic auth credentials.  We can do this easily by navigating to the AWS Console for Secrets Manager and clicking through to great a generic secret.  You can name it whatever you want, and set up replication/rotations however you'd like as well.

The key fields are:

* `opensearch.net.http.auth.user`: The username to use when accessing your source cluster
* `opensearch.net.http.auth.pass`: The password to user when accessing your source cluster


![Screenshot 2024-07-22 at 9 36 55 AM](https://github.com/user-attachments/assets/dde7e343-4a9c-4f0b-af6d-e7048ecd1b14)

## 3. Create an AWS Glue Connection

We next need to create an AWS Glue Connection in order to provide a path to our source cluster to AWS Glue.  Once again, we can do this via the AWS Console.  Navigate 
