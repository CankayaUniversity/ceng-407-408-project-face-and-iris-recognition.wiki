Table of Contents
###  1.Introduction 
*  1.1 Purpose 
*  1.2 Scope of Project 
*  1.3 Glossary 
*  1.4 References 
*  1.5 Overview of Document 
### 2.Overall Description 
* 2.1 System Environment 
* 2.1.1. Development Methodology 
* 2.2 Functional Requirements Specification 
* 2.3 User Specification
* 2.4 Non-Functional Requirements 
### 3. Requirement Specification 
  ### 3.1 External Interface Requirements 
* 3.1.1. User Interfaces 
* 3.1.2. Hardware Interfaces
* 3.1.3. Software Interfaces 
* 3.1.4. Communication Interfaces 
    ### 3.2 Functional Requirements 
* 3.2.1. Person Use Case 
* 3.2.2. Register Use Case 
* 3.2.3. Image Acquisition Use Case 
* 3.2.4. System Login Use Case 
* 3.2.5. Get Result Use Case 
* 3.2.6. Update Person Use Case 
* 3.2.7. Set Configurations Use Case 
     ### 3.3 Detailed Non-Functional Requirements 
* 3.3.1. Logical Structure of Data 
* 3.3.2. Security 
* 3.3.3. Maintainability 
* 3.3.4. Portability 
* 3.4 System Evolution 
* 3.5 Performance Requirements 
### List of Figures
* Figure 1 System Environment Use Case 
* Figure 2 Functional Requirements Use Case 
* Figure 3 Logical Structure of Data 
## 1.0. Introduction

### 1.1. Purpose
The purpose of this System Requirement Specification document is describing the security system which is called  Biometric identification based on Face and  Iris Recognition. This system aims to provide a security system which holds a personal information keep in safe and decrease the rate of information theft against who want to steal your private information. This document includes detailed information about requirements of the project. It also identifies the function and non-functional requirements with a use case diagram. Overall, this document is used for how to users interact with the system and understand how the mechanism work at backend without any problems and explains how concerns of the stakeholders are met.
### 1.2. Scope of Project
Most of the people are using a private computer to do their jobs in the company and they hide information in documents which relevant to work. Some information can be public and this files that are not important, if they are seized by someone else, but some files need a special protection system which is in the high-level secret status because people are wasting their time for hours on end and some hacker can steal their information from victim’s computer easily without any protection system and worst of all, people are unprepared for this situation. The application to be improved is Recognition of Human Iris and Face Patterns for Biometric Identification. This project involves developing an iris detection system in order to verify the uniqueness of the human iris and face by detecting the iris pattern from the image.

 We offer a high-level security system which is the Biometric based on Face and Iris Recognition for a company who want to save their information from hacker or information theft. The company should identify chosen workers to the security system according to document while using their iris and face pattern on the camera. After registration done, only chosen workers can access the high-level secret documents, if iris and face recognition can be done correctly. We are using Scale-invariant feature transform (SIFT) which is the fastest and reliable algorithm for working security system process. It is also more accurate than any other descriptors and it is independent of rotation, luminance, and scale, so its acceptable level is higher than other algorithms. Also acceptable level can be adjustable according to company’s request. While the people registration to the system, SIFT algorithm gets their image as a grayscale and create a matrix according to a pattern of iris and face, then it makes features personally from a created matrix and transfers the features to the database. When the people define their identity on the system, the SIFT algorithm gets current user’s features and it searches that features exist in the database or not. If exist, login can be done correctly, but if not exist in the database, the user cannot access the document which includes high-level secret information.

There are actors in the security system which are the worker and admin. Admin should identify worker to the system without any problem and worker should adjust position during interacting with the iris and face recognition on the camera for capturing best features. In addition, admin should update worker information on the database because some worker can wear a lens or worker can be injured in the face, so the admin should intervene to a situation with manually.

### 1.3. Glossary
<table>
  <tr>
    <th>Term</th>
    <th>Definition</th>   
  </tr>
  <tr>
    <td>Worker</td>
    <td >A person whose Iris and Face is to be recognized</td>
    
  </tr>
  <tr>
    <td>Admin</td>
    <td>A person who handles the application and enrolls a person image in the database</td>
    
  </tr>
  <tr>
    <td>Database</td>
    <td>Collection of all the information about the image of eye and data of a person</td>
    
  </tr>
  <tr>
    <td>SIFT</td>
    <td>Fastest and reliable algorithm for using security system process</td>
    
  </tr>
  <tr>
    <td>Face and Iris Recognition</td>
    <td>Control system for using human iris and face for login to the system</td>
    
  </tr>
  <tr>
    <td>Stakeholders</td>
    <td>Any person who has contributed to the project</td>
  
  </tr>
<tr>
    <td>Features</td>
    <td>Result of information of the matrix which derives from grayscale image</td>
    
  </tr>
<tr>
    <td>Grayscale</td>
    <td>A range of grey shades from white to black, as used in a monochrome display or printout[1]</td>
    
  </tr>
</table>

### 1.4. References
[1] Rouse, M. (2010, May). What is grayscale? – Definition from WhatIs.com. Retrieved December 03, 2017, from http://whatis.techtarget.com/definition/grayscale

### 1.5. OverView of Document
This will be the content and organization of the rest of this document
* · Chapter 2 will provide the overall description of the application.
* · Chapter 2.1 will contain the System Environment for the application
* · Chapter 2.2 will contain the Functional Requirements Specification for the application
* · Chapter 2.3 will contain the User Interface Specification for the application
* · Chapter 2.4 will contain the Non-Functional Requirements for the application
* · Chapter 3 will contain the Requirement Specification for the application
* · Chapter 3.1 will contain the External Interface Requirements for the application
* · Chapter 3.1.1 will contain User Interfaces
* · Chapter 3.1.2 will contain Hardware Interfaces
* · Chapter 3.1.3 will contain Software Interfaces
* · Chapter 3.1.4 will contain Communication Interfaces
* · Chapter 3.2 will contain the Functional Requirements for the application
* · Chapter 3.2.1 will contain Person Use Case
* · Chapter 3.2.2 will contain Register Use Case
* · Chapter 3.2.3 will contain Image Acquisition Use Case
* · Chapter 3.2.4 will contain System Login Use Case
* · Chapter 3.2.5 will contain Get Result Use Case
* · Chapter 3.2.6 will contain Update Person Use Case
* · Chapter 3.2.7 will contain Set Configurations Use Case
* · Chapter 3.3 will contain the Detailed Non-Functional Requirements for the application
* · Chapter 3.4 will contain the System Evolution for the application
* · Chapter 3.5 will contain the Performance Requirements

## 2.0. Overall Description
### 2.1 System Environment
This application is Iris and Face Recognition System as seens as Figure 1. Firstly, A person’s image should be provided using camera. Then, camera transfers it to the Iris and Face Recognition System. Next, image is preprocessed for features of face and iris. After that, they are compared with image in the system database and matched. The System Admin can do add and delete operations in database, can set approppriate match rate of accepting user and handle whole application.
<img src="https://i.hizliresim.com/ROjBGR.jpg">