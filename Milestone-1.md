# Welcome to the PhotoVault wiki!

## **Description:** <br>
PhotoVault is a website for photo storage. PhotoVault allows you to store your pictures on the cloud in an easy and secure way. Sign up, upload, search and download your pictures on the go.<br>

## Technologies:
* Frontend - React
* Microservices:
   * Python
   * Java
   * NodeJS
* Database - MongoDB

## Pre-requisite:

* Python 3.7 : https://www.python.org/downloads/release/python-370/
* Java SE JDK 1.8 : https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* Node v11.6.0 : https://www.npmjs.com/get-npm
* Maven : http://ftp.wayne.edu/apache/maven/maven-3/3.6.0/binaries/apache-maven-3.6.0-bin.zip
* Pip : https://pip.pypa.io/en/stable/installing/

## Napkin Diagram: 
![](https://github.com/airavata-courses/PhotoVault/blob/release-1.0.1/NapkinDiagram2.jpg)
## Architecture Diagram: 
![](https://github.com/airavata-courses/PhotoVault/blob/release-1.0.1/Architecture%20Diagram.jpeg)
  
## Setting up the project: 
The following setup works well for both Mac and Windows users 

### Upload Microservice: Django 
The upload microservice is used to upload the photos to the website and to the save the photo details in the database.

Make sure you have a python version of 3.6 or higher on your systems  
* Create folder "UploadImages" and run the following commands
* ```git clone https://github.com/airavata-courses/PhotoVault.git```
* ```cd PhotoVault``` 
* ```git checkout uploadImages``` 
* Assuming you have pip installed already, run the following commands
  * ```python –m pip install django``` (Make sure you have a version above 2.1 or higher)
  * ```pip install djongo```
  * ```pip install cloudinary```
  * ```pip install pymongo```
  * ```pip install django-cors-headers```
  * ```pip install djangorestframework```
  * ```pip install django-braces```
* Open the settings.py file in the django_test_project which is under upload-images/django_test_project in the PhotoVault folder and add the user, password and mlab credentials for the database from the email at line 113, 114, 115 
* From terminal go to PhotoVault -> upload-images -> django_test_project 
* Run the command ```python manage.py runserver``` to run the server 
 
### Login and Search Microservice (NodeJS)  
* Create folder "LoginSearch" run the following commands
* ```git clone  https://github.com/airavata-courses/PhotoVault.git```
* ```cd PhotoVault``` 
* ```git checkout loginSearch```
* In the keys.js file (config -> keys.js) replace line 2 with the line sent to you in the email
* Run the following commands
* ```npm i```
* ```npm start```

### Explore Microservice (Java): 
* Create folder "Explore" run the following commands
* ```git clone https://github.com/airavata-courses/PhotoVault.git``` 
* ```cd PhotoVault```
* ```git checkout exploreMicroservice``` 
* Import exploreImages directory into eclipse 
* Open application.properties file (src/main/resources) 
* Change line 4 with the line sent to you on your IU email 
* Run ExploreImagesApplication.java file (Download media -> src/main/java -> net.codejava.exploreImages -> ExploreImagesApplication.java) 

### Website (ReactJs)
* Create folder "Website" run the following commands
* ```git clone  https://github.com/airavata-courses/PhotoVault.git``` 
* ```cd PhotoVault```
* ```git checkout website```
* ```npm i```
* ```npm start```
 
## Contacts: 
Uteerna Koul (ukoul@iu.edu) <br>
Vrishali Bhor (vbhor@iu.edu) <br>
Murtaza Khambaty (mkhambat@iu.edu) 