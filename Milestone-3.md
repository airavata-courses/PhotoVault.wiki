# Task Accomplished
* Containerization using Docker
* Container management using Kubernetes
* Testing application's resilience to instance failures using Kube Monkey
* Capacity and load testing using JMeter 
* Continuous integration and continuous deployment using Jenkins

## Docker

## Kubernetes

## Kube Monkey

## JMeter

## Jenkins

We have 5 Jetstream instances. 

### Jobs and pipelines
* The job *triggerWebsitePipeline* gets triggered when there is a git push done on the 'docker_website' branch of the repository. Once this job gets completed, it starts the *websitePipeline* which deploys the website.
* The job *triggerJavaPipeline* gets triggered when there is a git push done on the 'docker_explore' branch of the repository. Once this job gets completed, it starts the *javaPipeline* which deploys the explore microservice.
* The job *triggerNodePipeline* gets triggered when there is a git push done on the 'docker_login_search' branch of the repository. Once this job gets completed, it starts the *nodePipeline* which deploys the search microservice.
* The job *triggerPythonPipeline* gets triggered when there is a git push done on the 'docker_uploadImages' branch of the repository. Once this job gets completed, it starts the *pythonPipeline* which deploys the upload microservice.

### Steps to run the project
* Jenkins Server is running at URL: http://149.165.156.42:8080/view/PhotoVault/ (Please mail us for username and password).
* Add dummy commit to the branches: docker_website, docker_login_search, docker_uploadImages, docker_explore (corresponding to each microservice) to run Jenkins 
* UI can be accessed on http://149.165.157.198:3000/