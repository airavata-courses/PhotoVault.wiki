## Tasks Accomplished
* OpenID Connect for Authentication
* Deployed all services across IU and TACC data centers 
* Used HAProxy and Nginx reverse proxy on IU and TACC 
* Setup Blue-Green deployment on Kubernetes for IU and TACC 
* Setup CI/CD to build and deploy Blue-Green Branches for each microservice
* Test cases for all microservices
* UI improvement

## Detailed Information

### Architecture Diagram:
![](https://github.com/airavata-courses/PhotoVault/blob/Diagrams/Kubernetes%20architecture_v2.jpg)

### OpenID Connect
We have integrated Auth0 with our application that provides authentication and authorization as a service. Users are able to log in either with username/password or with their Google accounts. We retrieve the user's profile after the login and apply our authorization policies.

### Setup HAProxy and Nginx reverse proxy on IU and TACC
For each data center, we had a new instance for High Availability Proxy. Each HAProxy is connected to both IU and TACC networks thereby ensuring that when any one of our data centers goes down, it redirects the traffic to the other data center. We can check the statistics of HAProxy on either HAProxy instances using the following URL:

**IU:** http://149.165.171.163/haproxy?stats 

**TACC:** http://129.114.104.64/haproxy?stats

We used Nginx to internally map all our microservices, eliminate the need to hard-code IP addresses and port numbers and make our code uniform across IU and TACC networks.

### Setup Blue-Green deployment on Kubernetes for IU and TACC
Each microservice has its own Blue deployment and Green deployment yaml file. Our Kubernetes cluster consists of 10 pods for each microservice i.e. 5 green pods and 5 blue pods. We have a different blue and green branch for each microservice so that one branch is always 1 commit ahead of the other. This would ensure that if the new commit has an issue or runs into an error then we can quickly switch the traffic to the other deployment.
We also have different docker files for each microservice (blue and green). 

### Setup CI/CD to build and deploy Blue, Green branches for each microservice
We have set up Jenkins pipeline for each variant i.e. blue and green of the microservices. The Jenkins pipeline will build and deploy whenever a new commit is pushed to any of the branches. Whenever a commit is made Jenkins will apply the latest deployment on the kubernetes master.

### Jenkins Pipelines
#### Website
**Blue IU:** <br>
Pipeline name: website_instance_1_blue <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/website_instance_1_blue/

**Green IU:** <br>
Pipeline name: website_instance_1_green <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/website_instance_1_green/

**Blue TACC:** <br>
Pipeline name: website_instance_2_blue <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/website_instance_2_blue/

**Green TACC:** <br>
Pipeline name: website_instance_2_green <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/website_instance_2_green/

***
#### LoginSearch
**Blue IU:** <br>
Pipeline name: node_instance_1_blue <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/node_instance_1_blue/

**Green IU:** <br>
Pipeline name: node_instance_1_green <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/node_instance_1_green/

**Blue TACC:** <br>
Pipeline name: node_instance_2_blue <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/node_instance_2_blue/

**Green TACC:** <br>
Pipeline name: node_instance_2_green <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/node_instance_2_green/

***
#### Upload
**Blue IU:** <br>
Pipeline name: python_instance_1_blue <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/python_instance_1_blue/

**Green IU:** <br>
Pipeline name: python_instance_1_green <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/python_instance_1_green/

**Blue TACC:** <br>
Pipeline name: python_instance_2_blue <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/python_instance_2_blue/

**Green TACC:** <br>
Pipeline name: python_instance_2_green <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/python_instance_2_green/

***
#### Explore
**Blue IU:**  <br>
Pipeline name: java_instance_1_blue <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/java_instance_1_blue/

**Green IU:** <br>
Pipeline name: java_instance_1_green <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/java_instance_1_green/

**Blue TACC:** <br>
Pipeline name: java_instance_2_blue <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/java_instance_2_blue/

**Green TACC:** <br>
Pipeline name: java_instance_2_green <br>
Pipeline URL: http://149.165.156.42:8080/view/Blue_Green/job/java_instance_2_green/

## Steps to run the Project:
* UI can be accessed on: <br>
**IU:** http://149.165.171.163 (HAProxy) <br>
**TACC:** http://129.114.104.27 (HAProxy)
* Jenkins Server: <br>
Jenkins Server is running at URL: http://149.165.156.42:8080/view/PhotoVault/ (The id and password will be e-mailed)
* KubeMonkey: <br>
KubeMonkey logs can be used to see the different pods of the microservices being terminated randomly. The deployment logs can be checked to see which pods were terminated and which pods are scheduled to terminate. From the log, we can also check how new pods were spawned immediately with no downtime.
* Kubernetes Dashboard: <br>
Kubernetes dashboard is a web-based UI for Kubernetes cluster. We can manage the applications running in the cluster and troubleshoot them using the dashboard. We have setup Kubernetes dashboard for both our Kubernetes masters. The dashboards can be accessed at:<br>
**IU:** https://149.165.157.198:31567/#!/overview?namespace=default <br>
**TACC:** https://129.114.104.199:31567/#!/overview?namespace=default <br>
(The token will be mailed to the peer reviewers and AI's)

## Development branches are as follows
### docker-ks8
**Branch URL: https://github.com/airavata-courses/PhotoVault/tree/docker_k8s**

**Description:** This branch contains all the YAML files that were used to create the services and deployments of our microservices. This branch also contains the configuration map and deployment files for Kube Monkey.

***
### website_blue and website_green: 
**Blue Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/website_blue

**Green Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/website_green

**Description:** This branch contains the code for the front end of the application

***
### loginSearch_blue and loginSearch_green:
**Blue Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/loginSearch_blue

**Green Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/loginSearch_green

**Description:** This branch contains the backend code for login to the website and code for the search microservice. 

***
### explore_blue and explore_green:
**Blue Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/explore_blue

**Green Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/explore_green

**Description:** This branch contains the code for explore microservice

***
### upload_blue and upload_green:
**Blue Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/upload_blue

**Green Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/upload_green

**Description:** This branch contains code for uploading the image microservice.

## Challenges faced
* **Blue-Green Deployment:** After doing initial research, we figured out multiple ways to implement Blue-Green deployment. Figuring out the best way for our architecture and application was a challenge.
* **OpenID Connect:** When implementing Oauth2, we were facing 'Invalid host header' issue while accessing the website using the domain name of the instance. Since we were unable to find a solution, we resorted to implementing Auth0 instead.
* Figuring out a way to not hard-code IP addresses and port numbers on IU and TACC - We used Nginx to solve the problem.

## Improvements from Milestone3
* Adding OAuth which provided another easier way for the users to log in to the website using their Gmail id.
* The distributed systems architecture has increased the scalability of the project.  
* Auto refresh after uploading the image added to the website.
* Added image carousel.

## Evolution over milestones
Over the course of four milestones, our architecture evolved tremendously.
* Initially during milestone 1, all our services were hosted on our local machine, replicating our application required others to manually install all dependencies. 
* Milestone 2 saw our microservices hosted on IU data center instances. Also, we used Jenkins to automate our CI/CD processes which would automatically build and deploy our services on virtual machines.
* Over Milestone 3, we dockerized all our services and used kubernetes to deploy them on multiple pods. Docker enabled us to make our services plug-and-play. Also, we used JMeter for capacity testing and Kube-Monkey for fault tolerance. 
* Finally, during Milestone 4, we replicated all our services on multiple data centers i.e. IU and TACC, used HAProxy to make sure that our application doesn't go down even if one of the datacenters is not available. We implemented blue-green deployment which has one branch, one release ahead of the other to ensure that if we encounter an error in the latest release we can immediately switch to the other service. We also added Auth0 to provide users with another method of authentication.