## Table of Contents
<ol>
   <li>Introduction
   <ul>
   <li>1.1 Purpose</li>
   <li>1.2 Scope of Project</li>
   <li>1.3 Glossary</li>
   <li>1.4 References</li>
   <li>1.5 Overview of Document</li>
   </ul>
   </li>
   <li>Overall Description
   <ul>
   <li>2.1 System Environment
   <ul>
   <li>2.1.1 Development Methodology</li></ul></li>
   <li>2.2 Glossary</li>
   <li>2.3 References</li>
   <li>2.4 Overview of Document</li>
   </ul>
   </li>
<li>Requirement Specification
   <ul>
   <li>3.1 External Interface Requirements
   <ul>
   <li>3.1.1 User Interfaces</li>
   <li>3.1.2 Hardware Interfaces</li>
   <li>3.1.3 Software Interfaces</li>
   <li>3.1.4 Communication Interfaces</li></ul></li>
   <li>3.2 Functional Requirements
   <ul>
   <li>3.2.1 Employee Use Case</li>
   <li>3.2.2 Register Use Case</li>
   <li>3.2.3 Image Acquisition Use Case</li>
   <li>3.2.4 System Login Use Case</li>
   <li>3.2.5 Get Result Use Case</li>
   <li>3.2.6 Update Employee Use Case</li>
   <li>3.2.7 Set Configurations Use Case</li></ul></li>
   <li>3.3 Detailed Non-Functional Requirements
   <ul>
      <li>3.3.1 Logical Structure of Data</li>
      <li>3.3.2 Security</li>
      <li>3.3.3 Maintainability</li>
      <li>3.3.4 Portability</li></ul></li>
   <li>3.4 System Evolution
<ul>
<li>3.4.1 Face Classification</li>
<li>3.4.2 Iris Recognition System</li>
<li>3.4.3 Iris Methods</li></ul>
</li>
   <li>3.5 System Requirements</li></ul>
<li>References</li>
   </ol>

## List of Figures

   <ul>
   <li>Figure 1 System Environment Use Case</li>
   <li>Figure 2 Functional Requirements Use Case</li>
   <li>Figure 3 Logical Structure of Data</li></ul>

## 1.0. Introduction

### 1.1. Purpose
<p align="justify">The purpose of this System Requirement Specification document is describing the security system which is called  Biometric identification based on Face and  Iris Recognition. This system aims to provide a security system which holds a personal information keep in safe and decrease the rate of information theft against who want to steal your private information. This document includes detailed information about requirements of the project. It also identifies the function and non-functional requirements with a use case diagram. Overall, this document is used for how users interact with the system and understand how the mechanism works at backend without any problems and explains how concerns of the stakeholders are met.</p>

### 1.2. Scope of Project
<p align="justify">Most of the people use a private computer to do their jobs in the company and they may need to hide information in documents which relevant to work. Some information can be public and this files that are not important, if they are seized by someone else, but some files need a special protection system which is in the high-level secret status because people are wasting their time for hours on end and some hacker can steal their information from victim’s computer easily without any protection system and worst of all, people are unprepared for this situation. The application to be improved is Recognition of Human Iris and Face Patterns for Biometric Identification. This project involves developing an iris detection system in order to verify the uniqueness of the human iris and face by detecting the iris pattern from the image.</p>

<p align="justify">We offer a high-level security system which is the Biometric based on Face and Iris Recognition for a company who want to save their information from a hacker or information theft. The company should identify chosen workers to the security system according to document while using their iris and face pattern on the camera. After registration done, only chosen workers can access the high-level secret documents, if iris and face recognition can be done correctly. We are using Scale-invariant feature transform (SIFT) which is the fastest and reliable algorithm for working security system process. It is also more accurate than any other descriptors and it is independent of rotation, luminance, and scale, so its acceptable level is higher than other algorithms. Also, the acceptable level of Face and Iris recognition can be adjustable according to company’s request. While the people registration to the system, SIFT algorithm gets their image as a grayscale and create a matrix according to a pattern of iris and face, then it makes features personally from a created matrix and transfers the features to the database. When the people define their identity on the system, the SIFT algorithm gets current user’s features and it searches that features exist in the database or not. If exist, login can be done correctly, but if not exist in the database, the user cannot access the document which includes high-level secret information.</p>

<p align="justify">There are actors in the security system which are the worker and admin. Admin should register worker to the system without any problem and the worker should adjust position during interacting with the iris and face recognition on the camera for capturing best features. In addition, admin should update worker information on the database because some worker can wear a lens or worker can be injured in the face, so the admin should intervene to a situation with manually.</p>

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
* · Chapter 3.2.1 will contain Employee Use Case
* · Chapter 3.2.2 will contain Register Use Case
* · Chapter 3.2.3 will contain Image Acquisition Use Case
* · Chapter 3.2.4 will contain System Login Use Case
* · Chapter 3.2.5 will contain Get Result Use Case
* · Chapter 3.2.6 will contain Update Employee Use Case
* · Chapter 3.2.7 will contain Set Configurations Use Case
* · Chapter 3.3 will contain the Detailed Non-Functional Requirements for the application
* · Chapter 3.4 will contain the System Evolution for the application
* · Chapter 3.5 will contain the Performance Requirements
* · Chapter 4.0 will contain References

## 2.0. Overall Description

### 2.1 System Environment
<p align="justify">This application is Iris and Face Recognition System as seems as Figure 1. Firstly, A person’s image should be provided using the camera. Then, camera transfers it to the Iris and Face Recognition System. Next, an image is preprocessed for features of face and iris. After that, they are compared with an image in the system database and matched. The System Admin can do add and delete operations in the database, can set appropriate match rate of accepting user and handle whole application.</p>

<img src="https://i.hizliresim.com/ROjBGR.jpg">

                    Figure 1 System Environment Use Case
### 2.1.1 Development methodology
<p align="justify">While developing the project, we have decided to use Scrum which is an agile software development methodology. Scrum is part of the Agile movement. Agile is a response to the failure of the dominant software development project management and borrows many principles from lean manufacturing. In a scrum, it has a sprint which includes work to do in the project. It takes a while almost between 2 and 4 weeks. If you add work to the sprint, you can not remove that work from the sprint. The team who developed the project should have a daily meeting every morning which should be maximum 10-15 minutes. Scrum has three major roles which are a scrum master, project owner, and development team. Scrum master generally manages the development team, product owner delivers the requirements. A development team is the team of developers who work on the project together according to schedule. There are several advantages of Scrum, Firstly, sprint releases end of each sprint. The team does not have to act according to the product owner, the team identifies their priority. Delivery happens according to the velocity of the team and development tools work like cross-functional. The team should use burndown graphics in a project [1]. The scrum board rebuilds while the beginning of each sprint. In addition, the scrum methodology is incremental and iterative, so we can change required changes at project according to customer feedback.</p>

### 2.2 Functional Requirements Specification
<p align="justify">In this section, use cases are outlined for every single actor. System admin is the main actor and just one use case belongs to the user. Functional Requirements of Requirement Specification and this section are similar to each other.</p>

### 2.3 User Interface Specification
<p align="justify">The framework holder is anticipated to be able to utilize button, pull-down menus, and comparative devices. A window with graphical client interface will be utilized. To begin with, of all we have chosen to store the highlights of iris of the pictures of an eye of people and utilize those highlights for acknowledgment. In case the input image's highlights coordinate up with the already put away highlights in the database, at that point a message will be shown illuminating an effective acknowledgment along with the subtle elements of the comparing individual. This is a unique plan. In the planning stage of the Iris Acknowledgment framework, the layout of the required screen designs, report formats, and menu structures will be chosen on.</p>

### 2.4 Non-Functional Requirements
<p align="justify">In the Face and Iris Recognition system, the input is an image. The system will be implemented in MATLAB. The user should not move during face and iris detection in order to obtain high quality results. In addition, the environment should not be too bright and dark while detecting the face and iris. MySQL database will be used for store the features which include an employee’s face and iris pattern and make a comparison between active employee’s feature with features for finding the current employee is exist  in the database. Windows operating system will execute the system.</p>

### Performance The System Requirements
The system will accept or reject user in 4 seconds, after scanning.

## 3.0. Requirements Specification

### 3.1 External Interface Requirements

### 3.1.1. User Interfaces
The user interface will run on Windows.

### 3.1.2. Hardware Interfaces
<p align="justify">The Face and Iris Recognition system require a camera. The camera requires necessary driver installed within the operating system. Also, it requires 1 USB port on the PC.</p>

### 3.1.3. Software Interfaces
There are no external software interface requirements.

### 3.1.4. Communication Interfaces
There are no external communications interface requirements

## 3.2 Functional Requirements
Use Case Diagram
<p align="justify">Use Case Diagram (UCD) for this project is shown in Figure 2. After some analysis of the system development process, The Use Case Diagram is created. This User Case Diagram can be modified during later parts of the project.</p>

<img src="https://i.hizliresim.com/5Gj30q.png">

### 3.2.1 Employee Use Case

### Specification of actors
In the analysis stage of the Face and Iris Recognition System development process, actors below are described so far.

<img src="https://i.hizliresim.com/2EpJ6N.png">

<img src="https://i.hizliresim.com/yzk0jM.png">

### 3.2.2 Register Use Case

### Specification of Use Cases

<img src="https://i.hizliresim.com/9DjmaO.png">

### 3.2.3 Image Acquisition Use Case
<img src="https://i.hizliresim.com/lbAO4l.png">

### 3.2.4 System Login Use Case
<img src="https://i.hizliresim.com/jQdyNG.png">

### 3.2.5 Get Result Use Case
<img src="https://i.hizliresim.com/Ayj1X7.png">

### 3.2.6 Update Employee Use Case
<img src="https://i.hizliresim.com/5GjDEM.png">

### 3.2.7 Set Configurations Use Case
<img src="https://i.hizliresim.com/3pkEWO.png">

## 3.3 Detailed Non-Functional Requirements
<p align="justify">Features of the face and iris of the image will be stored in the database instead of the whole image because it will use less memory and processing will be fast.</p>

### 3.3.1 Logical Structure of the Data

<img src="https://resmim.net/f/j8gsBr.png" />

### 3.3.2 Security
<p align="justify">The computer that runs the program will have its own security. Only the System Admin will log in to the system with his/her username and password. The person whose face and the iris are recognized will access to view the output.</p>

### 3.3.3 Maintainability
As a tool to obtain the ease of maintainability UML will be used in the development process.

### 3.3.4 Portability
To ensure portability, the application will be developed in MATLAB language.

## 3.4 System Evolution
<p align="justify">The Face and Iris Recognition application are developed in MATLAB. We are using MySQL as a database for storing features of employees. In the future, we can robust the algorithm to provide more accurate and consistent match-making recognition system. Also, we will reduce face and iris recognition time under the 4 sec. FIRec system is available on the laptop which has an internal camera, but we will think to achieve to carry FIRec system on the smartphone platform because the smartphone is more portable than a laptop and the employee maybe wants to reach the secret document urgently and inconspicuously. FIRec system can be used for healthcare areas like tracking patient registration, treatment in different departments, repetitive treatment, checkup arrangement & scheduling, health insurance cards and ambulance treatment document. Also, we are thinking to use FIRec system at bank ATMs and immigration system terminals for avoiding information theft and reducing crime rate for public safety.</p>

### 3.4.1 Face Classification

<p align="justify">Once the features are extracted and selected, the next step is to classify the image. Appearance-based face recognition algorithms use a wide variety of classification methods. Sometimes two or more classifiers are combined to achieve better results.</p>
<p align="justify">Classification algorithms usually involve some learning - supervised, unsupervised or semi-supervised. Unsupervised learning is the most difficult approach, as there are no tagged examples. However, many face recognition applications include a tagged set of subjects.</p>
<p>Classifiers</p>
<p align="justify">According to Jain, Duin and Mao [2], there are three concepts that are key in building a classifier - similarity, probability and decision boundaries. We will present the classifiers from that point of view.</p>
1. Similarity
<p align="justify">This approach is intuitive and simple. Patterns that are similar should belong to the same class. This approach have been used in the face recognition algorithms implemented later.</p>
2. Probability
<p align="justify">Some classifiers are build based on a probabilistic approach. Bayes decision rule is often used. The rule can be modified to take into account different factors that could lead to miss-classification.</p>
3. Decision boundaries
<p align="justify">This approach can become equivalent to a Bayesian classifier. It depends on the chosen metric. The main idea behind this approach is to minimize a criterion (a measurement of error) between the candidate pattern and the testing patterns. One example is the Fisher’s Linear Discriminant (often FLD and LDA are used interchangeably). It’s closely related to PCA.</p>

### 3.4.2 Iris Recognition System
<p>A typical iris recognition system involves following steps:</p>
<img src="https://i.hizliresim.com/VrR0Rj.png">
Figure 4 Iris Recognition System

<p align="justify">1-) The first step, image acquisition deals with capturing a sequence of iris images from the subject using cameras and sensors. These images should clearly show the entire eye especially iris and pupil part, and then some preprocessing operation may be applied to enhance the quality of image e.g. histogram equalization, filtering noise removal etc.</p>

<p align="justify">2-) The second step of iris recognition is to isolate the iris portion from the eye image, called segmentation. It is a technique required to isolate and exclude the artifacts as well as locating the circular iris region. The inner and the outer boundaries of the iris are calculated. Segmentation of iris depends on the quality of the eye images.</p>

**Hough Transform**

<p align="justify">Hough transform is a standard image analysis tool for finding curves that can be defined in a parametrical form such as lines, polynomials, and circles. The recognition of a global pattern is achieved using the local patterns. For instance, recognition of a circle can be achieved by considering the strong edges in an image as the local patterns and searching for the maximum value of a circular Hough transform.</p>
<p align="justify">We can implement this method in MATLAB® by first employing Canny edge detection to generate an edge map. Gradients were biased in the vertical direction for the outer iris/sclera boundary, as suggested by Wildes et al. [3]. Vertical and horizontal gradients were weighted equally for the inner iris/pupil boundary.</p>

<p align="justify">The range of radius values to search for was set manually, depending on the database used. For the CASIA database, values of the iris radius range from 90 to 150 pixels, while the pupil radius ranges from 28 to 75 pixels. In order to make the circle detection process more efficient and accurate, the Hough transform for the iris/sclera boundary was performed first, then the Hough transform for the iris/pupil boundary was performed within the iris region, instead of the whole eye region, since the pupil is always within the iris region.</p>

<img src="https://i.hizliresim.com/vj7brR.png">
**<p>Figure 5 Segmentation by Hough Transform</p>**
<p align="justify">3-) In third step segmented iris is normalized. The normalization process will produce iris regions, which have the same constant dimensions so that two images of the same iris under different conditions will have characteristic features at the same spatial location. In order to provide accurate recognition of individuals, the most discriminating information present in an iris pattern must be extracted in the fourth step. </p>
<p align="justify">4-) Only the significant features of the iris must be encoded so that comparisons between templates can be made. This paper mainly studies of different feature extraction algorithms available. Once the features of iris are extracted we are required to match the iris template with the available in the database. Most of the authors have calculated Hamming distance [4, 5] between two iris template. The Hamming distance algorithm employed also incorporates noise masking so that only significant bits are used in calculating the Hamming distance between two iris templates.</p>

### 3.4.3 Iris Methods

**1-) Phase Base Method**
<p align="justify">The phase-based method recognizes iris patterns based on phase information. Phase information is independent of imaging contrast and illumination. J.Daugman [6][7] designed and patented the first complete, commercially available phase-based iris recognition system in 1994. The eye images with a resolution of 80-130 pixels iris radius were captured with image focus assessment performed in real time. the results of the iris search greatly constrain the pupil search, concentricity of these boundaries cannot be assumed. Very often the pupil center is nasal, and inferior, to the iris center. Its radius can range from 0.1 to 0.8 of the iris radius. Thus, all three parameters defining the pupillary circle must be estimated separately from those of the iris. The pupil and iris boundary was found using integrodifferential operator.</p>

**2-) Approach Using Independent Component Analysis**
<p align="justify">The iris recognition system developed by Ya-Ping Huang [8] adopts Independent Component Analysis (ICA) to extract iris texture features. Image acquisition is performed at different illumination and noise levels. The iris localization is performed using integrodifferential operator and parabolic curve fitting from the inner to the outer boundary of iris, fixed number of concentric circles n with m samples on each circle is obtained. This is represented as a matrix n x m for a specific iris image which is invariant to rotation and size. The independent components are uncorrelated, determined from the feature coefficients. The feature coefficients are non-Gaussian and mutually independent. The basis function used is kurtosis. The independent components are estimated and encoded. The center of each class is determined by competitive learning mechanism which is stored as the iris code for a person. The average Euclidean distance classifier is used to recognize iris patterns.</p>

**3-) Approach Based On Active Contour**
<p align="justify">The active contour [9] is one of the methods, which has been used extensively in recent years for segmentation of images. Active contour is a two-dimensional curve in the image space whose deformation is based on energy minimization. In this method, first, a primary contour is defined close to the edge of the object in mind and then, in order to detect the edge, an energy function is specified for contour deformation. Finally, by minimizing the specified energy through various arithmetic techniques, the edge detection and segmentation process is completed.</p>

<img src="https://i.hizliresim.com/76ZNmY.png">
**<p>Figure 6 Methods and Size of Database</p>**

## 3.5 Performance Requirements
Camera’s visual must run smoothly without any error and delay more than 4sec to get the image of the user. This requirement is depended on many aspects of the user pc. Minimum requirements for running FIRec are:
1. GPU: Intel HD Graphics
1. CPU: Intel Celeron
1. Camera: Minimum 2MP Camera
1. USB port: 1x USB 2.0 or better port
1. Operating system: Windows XP or better

## 4.0 References
1. What is Agile? What is Scrum? (2017, August 01). Retrieved December 10, 2017, from https://www.cprime.com/resources/what-is-agile-what-is-scrum/
1. A. Jain, R. Duin, and J. Mao. Statistical pattern recognition: A review.
1. IEEE Transactions on Pattern Analysis and Machine Intelli-
1. gence, 22(1):4–37, January 2000.
1. L. Ma, Y. Wang, and D. Zhang, “Efficient iris recognition by characterizing key local variations,” IEEE Transactions on Image Processing, vol. 13, no. 6, pp. 739–750, June 2004.
1. A. K. Jain, R. Bolle, and S. Pankanti, Personal Identification in networked society, 2nd edition. Kluwer Academic Publisher, E.U.A., 1999.
1. A. K. Jain, A.Ross, and S. Prabhakar, “An introduction to biometric recognition,” IEEE Transactions on Circuits and Systems for Video Technology, vol. 14, no. 1, pp. 4–19, January 2004.
1. Daugman J, “How iris recognition works”, IEEE Transactions CSV, Vol.14, No.1, pp. 21-30, 2004. 
1. J. Daugman, “High Confidence Visual Recognition by a test of Statistical Independence”, IEEE Trans. Pattern Analysis and Machine Intelligence, Vol. 15, No.11, pp.1148-1161,1993. 
1. Ya-Ping Huang, Si-Wei Luo, En- Yi Chen, “An efficient iris recognition system”, International Conference on Machine Learning and Cybernetics, pp. 450-454, 2002. 
1. Seyyed Mohammad Sadegh Moosavi “A Novel Iris Recognition System Based on Active Contour”, Iranian Conference of Biomedical Engineering (ICBME2010), 3-4 November 2010.
