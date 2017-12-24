## Table of Contents
<ol>
   <li>INTRODUCTION
   <ul>
   <li>1.1 Purpose</li>
   <li>1.2 Scope of Project</li>
   <li>1.3 Glossary</li>
   <li>1.4 Overview of Document</li>
   <li>1.5 Motivation</li>
   </ul>
   </li>
   <li>ARCHITECTURE DESIGN
   <ul>
   <li>2.1 FIRec Design Approach
   <ul>
   <li>2.1.1 Class Diagram</li></ul></li>
   <li>2.2 Architecture Design of FIRec
   <ul>
   <li>2.2.1 Admin Menu</li>
   <li>2.2.2 Registration System</li>
   <li>2.2.3 Recognition System</li></ul>
   </li>
   <li>2.3 Activity Diagram</li>
   </ul>
   </li>
   <li>USE CASE REALIZATIONS
   <ul>
   <li>3.1 Brief Description of Figure 4
   <ul>
   <li>3.1.1 GUI Design</li>
   <li>3.1.2 Recognition System Design</li></ul></li></ul></li>
   <li>DETECTION
     <ul>
     <li>4.1 Face and Iris Detection</li></ul></li>
   <li>REFERENCES</li>
   </ol>

## List of Figures
* Figure 1 Gantt Chart of Work Plan
* Figure 2 Class Diagram of FIRec System
* Figure 3 Activity Diagram of FIRec System
* Figure 4 Project Components of FIRec
* Figure 5 Steps of Face Recognition System Application
* Figure 6 Steps of Iris Recognition System Application
* Figure 7 Face Recognition Approach
* Figure 8 Algorithm of FIRec detection part
* Figure 9 Taken/white balance corrected image and skin color segmentation 
* Figure 10 Facial Feature Extractions
* Figure 11 Algorithm of FIRec Recognition Part
* Figure 12 Acquired Image and Found Employee
* Figure 13 Facial Features Extraction on Face Employees and Classification of Face Image

## 1.INTRODUCTION

### 1.1 Purpose

<p align="justify">The purpose of this Software Design Document is providing the details of project titled as “FIRec: Biometric Identification based on Face and Iris Recognition”.</p>
<p align="justify">The target audience is especially, technological companies which want to keep in safe their information against threats. FIRec will provide private security to protect companies’ information with using face and iris pattern which employee authorized at the project. We goal to provide consistent, perfect security system for the companies which want to protect their private information.</p>
<p align="justify">The purpose of the FIRec project is to design to provide a security system which holds a personal information keep in safe and decrease the rate of information theft against who want to steal your private information. This document includes detailed information about requirements of the project. It also identifies the function and non-functional requirements with a use case diagram. Overall, this document is used for how  users interact with the system and understand how the mechanism works at backend without any problems and explains how concerns of the stakeholders are met.</p>
<p align="justify">In order to provide a better comprehension, this SDD includes various diagrams such as UML diagram of the project, activity diagram and block diagram.</p>

