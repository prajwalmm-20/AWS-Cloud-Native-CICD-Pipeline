# AWS Cloud-Native CI/CD Pipeline

## Project Overview

This project demonstrates a cloud-native Continuous Integration and Continuous Deployment (CI/CD) pipeline using AWS services.

## Services Used

- Amazon S3
- AWS CodePipeline
- AWS CodeBuild
- Amazon EventBridge

## Architecture

Source Bucket → CodePipeline → CodeBuild → Deployment Bucket → Static Website

## Features

- Automated deployment
- Continuous integration
- Continuous delivery
- Event-driven pipeline execution
- Static website hosting

## Project Workflow

1. Upload source code to S3 source bucket.
2. EventBridge detects changes.
3. CodePipeline starts automatically.
4. CodeBuild processes the build.
5. Website is deployed to S3 deployment bucket.
6. Updated website becomes available automatically.

## Screenshots

### Buckets

![Buckets](screenshots/01-Buckets.png)

### Source Bucket

![Source-Bucket](screenshots/02-Source-Bucket.png)

### Deployment Bucket

![Deployment-Bucket](screenshots/03-Deployment-Bucket.png)

### Codebuild Project

![Codebuild-Project](screenshots/04-Codebuild-Project.png)

### Successful Build

![Successful-Build](screenshots/05-Successful-Build.png)

### Successful Pipeline

![Successful-Pipeline](screenshots/06-Successful-Pipeline.png)

## Website Output

### Version 1 - Initial Deployment

![Version-1](screenshots/07-Version-1.png)

### Version 2 - Automatic Deployment

![Version-2](screenshots/08-Version-2.png)



## Skills Demonstrated

- AWS DevOps
- CI/CD
- CodePipeline
- CodeBuild
- S3 Static Hosting
- EventBridge
- Deployment Automation
