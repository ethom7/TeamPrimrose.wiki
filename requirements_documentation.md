# Requirements Documentation

## Introduction

### 1.2 Scope of the Product

We are developing a software system for the enterprise realm that is optimized for Microsoft Windows 7. Its intent is to provide a cohesive solution in today's modern business environment for employer and employee management, workforce management capabilities, and inventory management. The software will operate over a network connection using the Java programming language to provide a JAX-RS Jersey RESTful service implementation that is published on a Tomcat server. The client side will be implemented with HTML, CSS, and JavaScript programming languages to operate in a web browser. 

The RESTful web service structure provides the following main benefits:

  - Scalability: allowing for a large number of users
  - Portability: client interfaces can be easily built and adapted for a wide range of operating systems
  - Modifiability: allows for adaptation of the system over time to enable a longer product lifespan
  - Reliability:  a necessary feature intrinsic in the structure of the system

The software will provide user authentication for access control and enforce role authorization that will enable administration and features enablement/disablement for differing levels of access. 

### 1.2 Definitions, acronyms, and abbreviations

### 1.3 References
  - [RESTful API - JAX-RS 2.0 API Specification (Rev a)](https://jax-rs-spec.java.net/nonav/2.0-rev-a/apidocs/index.html)
  - [JBCrypt/BCrypt Java Password Hashing Algorithm](http://www.mindrot.org/projects/jBCrypt/)
* [License](http://www.mindrot.org/files/jBCrypt/LICENSE)
  - MongoDB Java Driver 3.3.0
* [API](http://api.mongodb.com/java/3.3/)
* [References](http://mongodb.github.io/mongo-java-driver/3.3/)
* [Source](https://github.com/mongodb/mongo-java-driver)
  - MongoDB Community Server 3.2.10
* [Download](https://www.mongodb.com/dr/fastdl.mongodb.org/win32/mongodb-win32-x86_64-2008plus-ssl-3.2.10-signed.msi/download)
* [MongoDB 3.2 Manual](https://docs.mongodb.com/manual/)
  - Apache Maven 3.3.9
* [Download](https://maven.apache.org/download.cgi)
* [Install](https://maven.apache.org/install.html)
* [Run](https://maven.apache.org/run.html)
  - Apache Tomcat 9.0.0.M13
* [Download](http://www-us.apache.org/dist/tomcat/tomcat-9/v9.0.0.M13/bin/apache-tomcat-9.0.0.M13-windows-x64.zip)
* [Setup](http://tomcat.apache.org/tomcat-9.0-doc/setup.html#Windows)
* [Documentation](http://tomcat.apache.org/tomcat-9.0-doc/index.html)
  - FasterXML Jackson JSON Processor 2.8.3
* [Licensing](http://wiki.fasterxml.com/JacksonLicensing)
* [Jackson-Core](https://github.com/FasterXML/jackson-core)
* [Jackson-Databind](https://github.com/FasterXML/jackson-databind)
* [Jackson-Annotations](https://github.com/FasterXML/jackson-annotations)
* [FAQ](https://github.com/FasterXML/jackson/wiki/FAQ)
  - Jersey RESTful Web Services in Java 1.19.2
* [License](https://jersey.java.net/license.html)
* [Documentation](https://jersey.java.net/documentation/1.19/)
* [Jersey-Server](https://mvnrepository.com/artifact/com.sun.jersey/jersey-server/1.19.2)
* [Jersey-Core](https://mvnrepository.com/artifact/com.sun.jersey/jersey-core/1.19.2)
* [Jersey-Servlet](https://mvnrepository.com/artifact/com.sun.jersey/jersey-servlet/1.19.2)
  - Joda Time 2.9.4
* [Joda-Time](https://mvnrepository.com/artifact/joda-time/joda-time/2.9.4)
* [License](http://www.apache.org/licenses/LICENSE-2.0.txt)
* [Documentation](http://www.joda.org/joda-time/)
  - JUnit 4.12
* [Download and Install](https://github.com/junit-team/junit4/wiki/Download-and-Install)
* [License](http://junit.org/junit4/license.html)
* [Documentation](https://github.com/junit-team/junit4/wiki)


## General Description

### 2.1 Product Perspective

Company A has a distributed workforce that currently relies on multiple products to manage their employees and their data.  We bundle the most common features together into one product to ease the burden of managing employees and allowing employees to have a better connection with their employer. It will provide a consistent user experience and cohesive user interaction through a single application to perform day-to-day tasks for both employees and managers. Most importantly it will provide information security through wire-level security as well as user authentication and authorization.

### 2.2 Product Functions

The software product will provide Company A with an enterprise level solution for their distributed work force. It will provide all employees access to view and update their employee information, their schedule and time off requests, and view summary reports and updates to the inventory for the locations they have been authorized for. It will offer management employees access and administration of employee information and reports, workforce scheduling and reports, and view full reports and make updates to the inventory of the locations they have been authorized for. 

### 2.3 User Characteristics
End-users of the application will be employees of Company A at all levels within the company. Employees will be able to successfully use the application with a one hour training session.

### 2.4 General Constraints
  - Must have network connectivity to use.

### 2.5 Assumptions and Dependencies
  - JRE (Java SE Runtime Environment) 1.7 or higher [for server]
  - Google Chrome Web Browser: version 53.0.2785 or higher
    - Linux, OS X and Windows
    - iOS 
    - Android

## Specific Requirements

### User Data

1.0.0 The User data and Employee data are maintained in separate databases.

1.0.1 The user is added to the database by administrator. 

1.0.2 The user password must be a minimum 12 characters and have at least one of each of the following capital letter, lowercase letter, number, and special character.

1.0.3 The user password must be reset every 90 days. 

1.0.4 The username is to be derived from the first two letters of the first name and first six letters of the last name. 

1.0.5 Duplicates are assigned the first available successive number.



1.0.0 The user is added to the database by an administrator.
1.1.0 The user password must be a minimum 12 characters and have at least one of each of the following: capital letter, lowercase letter, number, and special character.
1.2.0 The user password must be reset every 60 days.
1.3.0 Duplicate usernames are assigned the first available successive number.


### User Access and Authentication

1.0.5 A username and password must be authenticated prior to application access. 

1.0.6 Access logs are maintained daily in full for 30 days at which point they are archived.


2.0.0 Three unsuccessful attempts with an unknown username are recorded in an appropriate log.
2.1.0 Three unsuccessful attempts with a known username is recorded in an appropriate log and access for username is disabled for 15 minutes. Once disabled period has expired, three additional unsuccessful attempts with a known username is recorded in an appropriate log and access for username is disabled until it can be reset by a manager or administrator.
2.2.0 Access logs are maintained daily in full for 30 days at which point they are archived.


### Application Specific

3.0.0 Logs are kept for failed user access and changes made.

### System Requirements

4.0.0 An application that will perform on a company-provided tablet, phablet, smart phone, or computer that is OS independent (as they are able to choose from Apple or Android).

4.1.0 Login to the application is restricted to current employees that have been setup within the authorized user database. 

4.2.0 Employees are only able to view or make changes to their own information.

4.3.0 Managers are only able to perform administrative tasks upon employees within their own chain of command.

4.4.0 Employees are restricted to viewing summary reports or updating inventory for locations which they have been authorized for listed within the access control list.


