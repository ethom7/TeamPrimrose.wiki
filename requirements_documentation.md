# Requirements Documentation

## Introduction

### 1.1 Scope of the Product

We are developing a software system for the enterprise realm that is optimized for Microsoft Windows 7. Its intent is to provide a cohesive solution in today's modern business environment for employer and employee management, workforce management capabilities, and inventory management. The software will operate over a network connection using the Java programming language to provide a JAX-RS Jersey RESTful service implementation that is published on a Tomcat server. The client side will be implemented with HTML, CSS, and JavaScript programming languages to operate in a web browser. 

The RESTful web service structure provides the following main benefits:

  - Scalability: allowing for a large number of users
  - Portability: client interfaces can be easily built and adapted for a wide range of operating systems
  - Modifiability: allows for adaptation of the system over time to enable a longer product lifespan
  - Reliability:  a necessary feature intrinsic in the structure of the system

The software will provide user authentication for access control and enforce role authorization that will enable administration and features enablement/disablement for differing levels of access. 

### 1.2 Definitions, acronyms, and abbreviations

### 1.3 References
  - [Ninja Framework](http://www.ninjaframework.org/)
  - [Ninja Framework source code](https://github.com/ninjaframework/ninja)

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


