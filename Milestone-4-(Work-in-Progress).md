## Tasks Accomplished
* OpenID Connect for Authentication
* Deployed all services across IU and TACC datacenters
* Used HAProxy on IU and TACC
* Used Nginx Reverse Proxy for intra-network cluster communication
* Setup Blue-Green deployment on Kubernetes
* Setup CI/CD to build and deploy Blue, Green Branches for each microservice
* Made new improvements to the web app
---- Add improvements here ---------
## Detailed Information
### OpenID Connect
(Vrishali)
### Setup HAProxy on IU and TACC
(Uteerna and Murtaza)
### Setup Nginx Reverse Proxy for intra-network cluster communication
(Uteerna and Murtaza)
### Setup Blue-Green deployment on Kubernetes
(Uteerna and Murtaza)
### Setup CI/CD to build and deploy Blue, Green Brnaches for each microservice
(Vrishali)
### Additional Improvements
(Vrishali)

## Steps to run the Project
* UI can be accessed on http://http://149.165.171.163
* Jenkins Server: (Vrishali)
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