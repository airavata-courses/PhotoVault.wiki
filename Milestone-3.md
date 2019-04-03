## Tasks Accomplished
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
* We also set up 3 slave Kubernetes machines to run the containers in its pods.
* Kubernetes master handled the deploying of containers and the replicas on the slave nodes.

### Fault tolerance using Kube Monkey 
Kube Monkey is a Kubernetes variant of Chaos Monkey. Kube Monkey randomly terminates the pods to see the effect of load balancing of the Kubernetes system. If we see the Kube monkey logs, we notice that it randomly kills different pods in the whitelisted namespaces at a scheduled time or periodically. We can also specify the blacklisted namespaces to make sure that Kube Monkey does not affect them. Kubernetes master then deploys new containers to ensure that the count of replicas is maintained. We can see the pods tables to understand that even before SIGTERM command is executed at the cluster i.e. the pods are killed, the new pod is already building and ready to accept the requests received by the microservice. We can check the creating and terminating of the pods using the command ```watch kubectl get pods```.

**For peer reviewers:**
While testing please let us know and we will start Kube Monkey.

## Load Balance testing on microservices using JMeter
We started with testing the load on the UI, then went on to our different microservices such as Search, Explore and Upload images.

**The throughput/second and error rate for UI for 3 replicas**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         5000   | 0.0  |    1013.4 |
|         7000  | 0.0   |    1430.6  |
|         10000  |  0.0 | 860.8

**The throughput/second and error rate for Search microservice for 3 replicas**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         5000   | 0.0  |    489.9 |
|         7000  | 1.91   |    319.4  |
|         10000  |  5.26 | 891.7

**The throughput/second and error rate for Explore microservice for 3 replicas**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         5000   | 0.0  |    1134.6 |
|         7000  | 0.27   |    1435.9  |
|         10000  |  0.0 | 2093.8

**The throughput/second and error rate for Upload microservice for 3 replicas**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         500   | 0.0  |    37.7 |
|         700  | 0.43   |    28  |
|         1000  |  8.1 | 32.4

**The throughput/second and error rate for UI for 5 replicas**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         5000   | 0.0 | 3355.7 |
|         7000   | 0.0 | 1497.6 |
|         10000  | 0.0 | 1779.4

**The throughput/second and error rate for Search microservice for 5 replicas**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|         5000   | 0.0  | 1112.6 |
|         7000   | 0.0  | 706.7  |
|         10000  | 0.0 | 971.5

**The throughput/second and error rate for Explore microservice for 5 replicas**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|       5000    | 0.0  |    1198.5 |
|       7000    | 0.0  |    3800.2 |
|      10000    | 4.63 | 1470.4

**The throughput/second and error rate for Upload microservice for 5 replicas**

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|      500      | 0.0   | 36.5 |
|      700      | 0.29  | 25.8 |
|     1000      | 15.7  | 32.3

The images of the load balance testing using JMeter can be accessed at https://github.com/airavata-courses/PhotoVault/wiki/Milestone-3--JMeter

To improve the throughput, we can reduce the number of HTTP requests, cache as much as possible, and load JavaScript asynchronously.

We have observed that our UI gives a large throughput, however, our other microservices do not. We believe, since all of our microservices interact with a 3rd party MongoDB database (mLab), the throughput is reduced. Making lesser calls to mLab could probably improve the throughput of the microservices.

**Microservice Capacity:**
Our microservices experience significant failure rates only after exceeding the number of requests (capacity) mentioned below:

|   Microservice|  Capacity 	|
|:--:	|:---:	|
|  UI      | 32000   | 
|      Search | 18000  | 
|     Explore | 15000  |
|     Upload  | 2000

To improve our capacity, we increased the number of replicas we had. We started off with 1 replica, went on to 3 and then 5. As our replicas increased, we observed that our error rate reduced. Increasing the number of replicas from 5 to 8 (or even more) is one possible solution to improving the capacity of our system.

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

## Challenges faced
**Docker:** All our microservices were in different programming language and hence we had to build and deploy them to a container in different ways.

**Kubernetes:** We faced issues while trying to setup Kubernetes cluster especially when we were trying to create deployments for different services. Our front end was not accessible from the Kubernetes master and we had to start working on it from scratch to get it to work properly.

**Kube Monkey:** Kube monkey does not have enough documentation and hence we faced little difficulty in understanding its working and setting it up with our existing implementations.

**JMeter:** We faced memory issues while executing the test plans with a higher number of requests and we had to update the heap size to make sure that the test plans executed successfully.
