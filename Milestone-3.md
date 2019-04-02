# Task Accomplished
* Service registry and discovery using Consul
* CI/CD using Jenkins

## Consul
Consul is a service mesh solution providing a full featured control plane with service discovery, configuration, and segmentation functionality. The key features of Consul include Service Discovery, Health Checking, KV Store, Secure Service Communication, and Multi Datacenter. Every node that provides services to Consul runs a Consul agent.The agents talk to one or more Consul servers. The Consul servers are where data is stored and replicated. The servers themselves elect a leader. 
### Consul usage in PhotoVault
* Consul servers are running on 5 different instances including the instances which have the 3 microservices i.e. Upload, Search and Explore on them, one which has login/register on it and another one server which acts as the Consul Leader(149.165.156.193).
* We have eliminated the use of hard-coded API calls to the server by using Consul's discovery feature. A Generic API call which looks like this http://149.165.170.233:8000/upload becomes http://uploadService.service.consul:8000/upload. This masks the IP addresses and is helpful when we are making multiple instances of the same service. We do not have to make any changes to the API call every time a new instance is added. Name resolution will be done in all the consul cluster members.
* All the service registration to consul agents are done automatically by the services (Python, Node JS and Java services) once it starts thus eliminating static configuration files.
* All the services have health check setup which hits the health API endpoint on the service. And if the health is critical(i.e. service fails to work or crashes), service will be automatically be de-registered by consul thus eliminating failures in the application.
* Consul's inbuilt KV store is used to load DB configuration in the various services interacting with Database. KV store provides an encrypted Key-Value store and values can be accessed using the consul agent's localhost endpoint. 

For more information on Consul please visit https://www.consul.io/docs/index.html

## CI/CD using Jenkins
URL: http://149.165.156.42:8080/view/PhotoVault/

We have 5 Jetstream instances. One instance is the Kubernetes master and the UI. 3 instances are running micro-services. All services are deployed automatically on respective VMs(we have implemented Master-Worker configuration for Jenkins).
### Jobs and pipelines
* *triggerWebsitePipeline* job gets triggered when there is a git push done on the 'docker_website' branch of the repository. Once this job gets completed, it starts the *website_pipeline* which deploys the website.
* UploadImages: It is responsible for CI/CD for uploadImage. It clones the git repo and deploys the uploadImages microservice.
* loginSearch: It is responsible for CI/CD for loginSearch. It clones the git repo and deploys the loginSearch microservice.
* explore: It is responsible for CI/CD for explore. It clones the git repo and deploys the explore microservice.
### Steps to run the project
* Jenkins Server is running at http://149.165.156.42:8080 (Please mail us for username and password).
* Add dummy commit to the branches: website, loginSearch, uploadImages, explore (corresponding to each microservice) to run Jenkins 
* UI can be accessed on http://149.165.156.42:3000/
## Any Challenges faced
### Master Worker configuration in Jenkins
* Jenkins Master was unable to authorize with Worker through SSH due to improper permissions in Worker machines. This was resolved by making Master and Worker users as sudoers.
### Understanding Consul
* Understanding what Consul does and how it can be integrated with our website. 