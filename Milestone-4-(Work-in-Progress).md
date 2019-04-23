## Tasks Accomplished
* OpenID Connect for Authentication
* Deployed all services across IU and TACC data centers
* Used HAProxy on IU and TACC
* Used Nginx Reverse Proxy for intra-network cluster communication
* Setup Blue-Green deployment on Kubernetes
* Setup CI/CD to build and deploy Blue-Green Branches for each microservice
* Made new improvements to the web app
---- Add improvements here ---------
## Detailed Information
### OpenID Connect
(Vrishali)
### Setup HAProxy on IU and TACC
We are using a new instance on each of our data centers for HAProxy. Each HAProxy is connected to both IU and TACC networks thereby ensuring that when any one of our data centers goes down, it redirects the traffic to the other network.
### Setup Nginx Reverse Proxy for intra-network cluster communication

We used Nginx to internally map all our microservices, eliminate the need to hard-code IP addresses and port numbers, and make our code uniform across IU and TACC networks.

### Setup Blue-Green deployment on Kubernetes

Each microservice has its own Blue deployment and Green deployment file. Our Kubernetes cluster consist of 6 pods for each microservice i.e. 5 green pods and 5 blue pods.
We also have different branches and docker files for each microservice (blue and green). The entire idea is that incase of a bug or error on a blue pod the traffic can quickly be switched on to the green pod and vice-versa.

### Setup CI/CD to build and deploy Blue, Green branches for each microservice
(Vrishali)
### Additional Improvements
(Vrishali)

## Steps to run the Project
* UI can be accessed on
IU: http://149.165.171.163 <br/>
TACC: http://129.114.104.27
* Jenkins Server: <br/>
(Vrishali)
* Check KubeMonkey logs to see different microservices being terminated and check deployment logs to see how pods were killed and new pods were spawned immediately (Zero downtime)
* Kubernetes Dashboard: (Uteerna) 

## Development branches are as follows

### docker-ks8
**Branch URL: https://github.com/airavata-courses/PhotoVault/tree/docker_k8s**
**Description:** This branch contains all the YAML files that were used to create the services and deployments of our microservices. This branch also contains the configuration map and deployment files for Kube Monkey.

### website_blue and website_green: 
**Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/website_blue

https://github.com/airavata-courses/PhotoVault/tree/website_green

**Jenkins pipeline:** (Vrishali)
**Description:** This branch contains the code for the front end of the application

### loginSearch_blue and loginSearch_green:
**Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/loginSearch_blue

https://github.com/airavata-courses/PhotoVault/tree/loginSearch_green

**Jenkins pipeline**: (Vrishali)

**Description:** This branch contains the backend code for login tot he website and code for the search microservice. 

### explore_blue and explore_green:
**Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/explore_blue

https://github.com/airavata-courses/PhotoVault/tree/explore_green

**Description:** This branch contains the code for explore microservice

### upload_blue and upload_green:
**Branch URL:** https://github.com/airavata-courses/PhotoVault/tree/upload_blue

https://github.com/airavata-courses/PhotoVault/tree/upload_green

**Jenkins pipeline:** (Vrishali)

**Description:** This branch contains code for uploading the image microservice.

## Challenges faced
* **Blue-Green Deployment:** After doing initial research, we figured out multiple ways to implement Blue-Green deployment. Figuring out the best way for our architecture and application was a challenge.
* **OpenID Connect:** (Vrishali)
* Figuring out a way to not hard-code IP addresses and port numbers on IU and TACC - We used Nginx to solve the problem.

