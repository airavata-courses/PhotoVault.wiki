# Task Accomplished
* Service registry and discovery using Consul
* CI/CD using Jenkins

## Consul
Consul master is running on 149.165.156.193 (mkhambat-instance2) start the consul server.

## CI/CD using Jenkins
URL: http://149.165.156.42:8080/

We created 6 Jetstream instances. One instance is dedicated to run Jenkins server and the UI. 3 instances are running micro-services. All services are deployed automatically on respective VMs(we have implemented Master-Worker configuration for Jenkins).
### Jobs
* website: This job is responsible for CI/CD for the website. It clones the git repo and deploys the website.
* UploadImages: It is responsible for CI/CD for uploadImage. It clones the git repo and deploys the uploadImages microservice.
* loginSearch: It is responsible for CI/CD for loginSearch. It clones the git repo and deploys the loginSearch microservice.
* explore: It is responsible for CI/CD for explore. It clones the git repo and deploys the explore microservice.
### Steps to run the project
* Jenkins Server is running at http://149.165.156.42:8080 (Please mail us for username and password).
* Add dummy commit to the branches: website, loginSearch, uploadImages, explore (corresponding to each microservice) to run Jenkins 
* UI can be accessed on http:// 149.165.156.42:3000/
## Any Challenges faced
### Master Worker configuration in Jenkins
Jenkins Master was unable to authorize with Worker through SSH due to improper permissions in Worker machines. This was resolved by making Master and Worker users as sudoers.