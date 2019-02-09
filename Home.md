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
![](https://github.com/airavata-courses/PhotoVault/blob/stagingBranch/Napkin%20Diagram.jpeg)
## Architecture Diagram: 
![](https://github.com/airavata-courses/PhotoVault/blob/stagingBranch/Architecture%20Diagram.jpeg)
  
## Setting up the project: 
The following setup works well for both Mac and Windows users 
### Upload Microservice: Django 
Make sure you have a python version of 3.6 or higher on your systems.  
* git clone https://github.com/airavata-courses/PhotoVault.git  
* cd PhotoVault 
* git checkout uploadImages 
* git pull 
* Follow the following steps for installing Django and running the micro service. 
  * Assuming you have pip installed already, install django using python –m pip install django 
  * Check for the version of Django using the command python –m django –version and make sure you have a version above 2.1 or higher so you can run the code properly. 
  * Install Djongo engine and cloudinary using the command pip install djonjo and pip install cloudinary. 
  * Also, use the following commands to install the other modules:
    * pip install pymongo
    * pip install django-cors-headers
    * pip install djangorestframework
    * pip install django-braces
  * Open the settings.py file in the django_test_project which is under upload-images/django_test_project in the PhotoVault folder and add the user, password and mlab credentials for the database from the email at line 113, 114, 115. 
  * Install cors on your terminal using command pip install django_cors_headers 
  * From terminal go to PhotoVault folder then upload-images and then to django_test_project and run the command python manage.py   runserver to run the server. 
 
### Front end ReactJs and Search Microservice(NodeJS)  
* git clone  https://github.com/airavata-courses/PhotoVault.git 
* cd PhotoVault 
* git checkout GalleryPage 
* git pull 
* Import the project into VS code 
* Create a terminal in VS code  
  * run “npm i"  
  * run “cd client”  
  * run “npm i"  
  * Run cd.. 
  * Run “npm run dev” which will start your front end (localhost:3000) and back end server for Node JS(localhost:5000) 
* In the keys.js file (config -> keys.js) replace line 2 with the line sent to you in the email 
 
### Java Spring Microservice: 
* git clone https://github.com/airavata-courses/PhotoVault.git 
* cd photoVault 
* git checkout downloadMicroservice 
* git pull 
* Import download media into eclipse 
* Run the project as a java application 
* Open application.properties file (src/main/resources) 
* Change line 4 with the line sent to you on your IU email 
* Run DownloadMediaApplication.java file (Download media -> src/main/java -> net.codejava.download.media -> DownloadMediaApplication.java) 
 
## Contacts: 
Uteerna Koul (ukoul@iu.edu) <br>
Vrishali Bhor (vbhor@iu.edu) <br>
Murtaza Khambaty (mkhambat@iu.edu) 