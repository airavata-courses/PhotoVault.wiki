# Task Accomplished
* Containerization using Docker
* Container management using Kubernetes
* Testing application's resilience to instance failures using Kube Monkey
* Capacity and load testing using JMeter 
* Continuous integration and continuous deployment using Jenkins

## Docker
All the microservices were containerized using Docker and stored on DockerHub. These containers had all the configuration and secret files setup to ensure plug and play functionality on the Kubernetes service.

## Kubernetes
### Kubernetes architecture diagram
<img src = "https://github.com/airavata-courses/PhotoVault/blob/Diagrams/Kubernetes%20architecture.jpg" width="600" height="800"/>

### Setup Kubernetes master-slave configuration configuration
* We created a Kubernetes cluster. The master was set up on an Ubuntu 18.04 Quad flavor instance.
* We also set up 2 slave Kubernetes machines to run the containers in its pods.
* Kubernetes master handled the deploying of containers and the replicas on the slave nodes.

### Fault tolerance using Kube Monkey 
Kube Monkey is a Kubernetes variant of Chaos Monkey. Kube Monkey randomly terminates the pods to see the effect of load balancing of the Kubernetes system. If we see the Kube monkey logs, we notice that it randomly kills different pods in the whitelisted namespaces at a scheduled time or periodically. We can also specify the blacklisted namespaces to make sure that Kube Monkey does not affect them. Kubernetes master then deploys new containers to ensure that the count of replicas is maintained. We can see the pods tables to understand that even before SIGTERM command is executed at the cluster i.e. the pods are killed, the new pod is already building and ready to accept the requests received by the microservice. We can check the creating and terminating of the pods using the command ```watch kubectl get pods```.

**For peer reviewers:**
While testing please let us know and we will start Kube Monkey.

## Load Balance testing on microservices using JMeter

## Jenkins
### Jobs and pipelines
* The job *triggerWebsitePipeline* gets triggered when there is a git push done on the 'docker_website' branch of the repository. Once this job gets completed, it starts the *websitePipeline* which deploys the website.
* The job *triggerJavaPipeline* gets triggered when there is a git push done on the 'docker_explore' branch of the repository. Once this job gets completed, it starts the *javaPipeline* which deploys the explore microservice.
* The job *triggerNodePipeline* gets triggered when there is a git push done on the 'docker_login_search' branch of the repository. Once this job gets completed, it starts the *nodePipeline* which deploys the search microservice.
* The job *triggerPythonPipeline* gets triggered when there is a git push done on the 'docker_uploadImages' branch of the repository. Once this job gets completed, it starts the *pythonPipeline* which deploys the upload microservice.

### Steps to run the project
* Jenkins Server is running at URL: http://149.165.156.42:8080/view/PhotoVault/ (Please mail us for username and password).
* Add dummy commit to the branches: docker_website, docker_login_search, docker_uploadImages, docker_explore (corresponding to each microservice) to run Jenkins 
* UI can be accessed on http://149.165.157.198:30001/

## Development branches are as follows:
### docker-ks8: 
  **__Branch URL:__** https://github.com/airavata-courses/PhotoVault/tree/docker_k8s <br>
  **__Description:__** This branch contains all the YAML files that were used to create the services and deployments of our microservices. This branch also contains the configuration map and deployment files for Kube Monkey.
****
### docker_website: 
  **Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/docker_website <br>
  **Jenkins pipeline:** http://149.165.156.42:8080/view/PhotoVault/job/websitePipeline/ <br>
  **Description:** This branch contains the code for the front end of the application. 
****  
### docker_login_search: 
  **Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/docker_login_search <br>
  **Jenkins pipeline:** http://149.165.156.42:8080/view/PhotoVault/job/nodePipeline/ <br>
  **Description:** This branch contains the backend code for the login to the website and the code for the search microservice.
****
### docker_explore: 
  **Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/docker_explore <br>
  **Jenkins pipeline:** http://149.165.156.42:8080/view/PhotoVault/job/javaPipeline/ <br>
  **Description:** This branch contains the code for the explore microservice.
****
### docker_uploadImages: 
  **Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/docker_uploadImages <br>
  **Jenkins pipeline:** http://149.165.156.42:8080/view/PhotoVault/job/pythonPipeline/ <br>
  **Description:** This branch contains the code for the uploading the image microservice.