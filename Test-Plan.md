  
Table of Contents
<ol>
<li>INTRODUCTION 
<ul>
<li>1.1	Version Control	</li>
<li>1.2	Overview	</li>
<li>1.3	Scope	</li>
<li>1.4	Terminology	</li></ul></li>
<li>FEATURES TO BE TESTED	
<ul>
<li>2.1	Graphical User Interface (GUI)	</li></ul></li>
<li>ITEM PASS/FAIL CRITERIA	
<ul>
<li>3.1	Exit Criteria	</li></ul></li>
<li>REFERENCES	</li>
<li>TEST DESIGN SPECIFICATIONS	
<ul>
<li>5.1	Graphical User Interface (GUI)	
<ul>
<li>5.1.1	Subfeatures to be tested
<ul>	
<li>5.1.1.1	Main Menu	
<ul>
<li>5.1.1.1.1	Register Button	</li>
<li>5.1.1.1.2	Verify Button</li>	
<li>5.1.1.1.3  Admin Login Button	</li></ul></li>
<li>5.1.1.2	Admin Menu
<ul>	
<li>5.1.1.2.1  Update Button</li>	
<li>5.1.1.2.2  Approve Button</li>
<li>5.1.1.2.3 Update an Employee Button</li></ul></ul></li></ul></li>	
<li>5.2	Pages	
<ul>
<li>5.2.1	Subfeatures to be tested	
<ul>
<li>5.2.1.1	Register Page	</li>
<li>5.2.1.2	Update Page	</li>
<li>5.2.1.3	Update an employee</li>	
<li>5.2.1.4	Delete an employee</li>	
<li>5.2.1.5	Approve  Page	</li>
<li>P_APP.02</li></ul></li></ul></li>
<li>5.3	Face and Iris Recognition System
<ul>	
<li>5.3.1	Subfeatures to be tested
<ul>	
<li>5.3.1.1	Face Recognition System	</li>
<li>5.3.1.2	Iris Recognition System	</li><ul></li></ul></li></ul></li>	
<li>Detailed Test Cases	
<ul>
<li>6.1	MM_REG_BTN.01	</li>
<li>6.2	MM_VER_BTN.01	</li>
<li>6.3	MM_ADLG.01</li>	
<li>6.4	MM_ADLG.02</li>	
<li>6.5	AD_UPD_BTN.01</li>	
<li>6.6	AD_APP_BTN.01	</li>
<li>6.7	AD_UP_EMP_BTN.01</li>	
<li>6.8	AD_DEL_EMP_BTN.01</li>	
<li>6.9	AD_MATCH_RATE_BTN.01</li>	
<li>6.10	P_REG.01</li>	
<li>6.11	P_UPD.01</li>	
<li>6.12	P_APP.01</li>	
<li>6.13	P_APP.02</li>	
<li>6.14	P_UPD_EMP.01</li>	
<li>6.15	P_DLT.01</li>	
<li>6.16	F_REC.01</li>	
<li>6.17	F_REC.02</li>	
<li>6.18	I_REC.01</li>	
<li>6.19	I_REC.02</li></ul></li>	

 
# 1.	INTRODUCTION
## 1.1	Version Control
<a href="https://resimyukle.xyz/resim/RbAG9B"><img src="https://i.resimyukle.xyz/RbAG9B.png" /></a>

## 1.2	Overview
<p align="justify">The use case of Biometric Identification based on Face and Iris Recognition’s system employees namely workers, and also the FIRec system has a employees’ face and iris features and admin which had been determined in SRS document will be tested.</p>

## 1.3	Scope
<p align="justify">This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan.</p>

1.4Terminology

<a href="https://resimyukle.xyz/resim/QQ4TWO"><img src="https://i.resimyukle.xyz/QQ4TWO.png" /></a>

	
# 2.FEATURES TO BE TESTED
<p align="justify">This section lists and gives a brief description of all the major features to be tested. For each major feature, there will be a Test Design Specification added at the end of this document.</p>

## 2.1	Graphical User Interface (GUI)
<p align="justify">In project, graphical user interface components are used. The GUI part is divided into three parts which are Main Menu, Admin Menu. Every part of the GUI also includes smaller parts. GUI part includes testing of the functions of GUI components which are used in the project such as button, panel, text, etc.</p>

# 3.ITEM PASS/FAIL CRITERIA
## 3.1	Exit Criteria

* 100% of the test cases are executed
* 99.9% of the test cases passed
* All High and Medium Priority test cases passed

# 4.REFERENCES
1. Group14_SRS_100,  March 13, 2018
1. Group14_SDD_100, March 13,2018
 

# 5.TEST DESIGN SPECIFICATIONS
## 5.1	Graphical User Interface (GUI)

### 5.1.1	Subfeatures to be tested
### 5.1.1.1	Main Menu

### 5.1.1.1.1	 Register Button
<p align="justify">The participant can select the register button. If Register Button is selected, the employee will fill information about him/herself, then the camera will take a photo which includes face and iris features of the employee.</p>

### 5.1.1.1.2	 Verify Button
<p align="justify">A participant can select the verify button. If the face and iris data of person match is correct, it verifies.</p>

### 5.1.1.1.3  Admin Login Button
<p align="justify">Admin has to login to the system by entering the password for being able to change the question.</p>

### 5.1.1.2	Admin Menu

### 5.1.1.2.1  Update Button
The participant can continue simulation by selecting the “Continue” button.

###  5.1.1.2.2  Approve Button
The participant can change volume by selecting the “Volume Setting” button.
 

### 5.1.1.2.3 Update an Employee Button
<p align="justify">The participant can gain information about how to use the simulation with selecting “Display Instruction” button. This button displays a panel which includes instructions about how to use the simulation.</p>

### 5.1.1.2.4 Delete an Employee Button
<p align="justify">The participant can gain information about how to use the simulation with selecting “Display Instruction” button. This button provides to remove the employee.</p>

### 5.1.1.2.5 Set Match Rate Button
<p align="justify">The participant can gain information about how to use the simulation with selecting “Display Instruction” button. This button displays a match rate which includes matching the rate of the employee.</p>


### 5.1.2 Test Cases

<a href="https://resimyukle.xyz/resim/2Ca3QJ"><img src="https://i.resimyukle.xyz/2Ca3QJ.png" /></a>
<a href="https://resimyukle.xyz/resim/4czW3a"><img src="https://i.resimyukle.xyz/4czW3a.png" /></a>
<a href="https://resimyukle.xyz/resim/14zPT5"><img src="https://i.resimyukle.xyz/14zPT5.png" /></a>

## 5.2	Pages

### 5.2.1	Subfeatures to be tested
### 5.2.1.1	Register Page
To register an employee.

### 5.2.1.2	Update Page

Admin can update himself/herself.
### 5.2.1.3	Update an employee
Admin can update an employee.
### 5.2.1.4	Delete an employee
Admin can delete an employee.
### 5.2.1.5	Approve  Page
Admin can approve an application.

### 5.2.2	Test Cases

<a href="https://resimyukle.xyz/resim/AWA6BS"><img src="https://i.resimyukle.xyz/AWA6BS.png" /></a>


## 5.3	Face and Iris Recognition System

### 5.3.1	Subfeatures to be tested
### 5.3.1.1	Face Recognition System
After giving image to face recognition system, it will verify or reject the image.
### 5.3.1.2	Iris Recognition System
After giving image to iris recognition system, it will verify or reject the image.

### 5.3.2 Test Cases

<a href="https://resimyukle.xyz/resim/S2PdeV"><img src="https://i.resimyukle.xyz/S2PdeV.png" /></a>
 

# 6.	Detailed Test Cases
### 6.1	MM_REG_BTN.01
<a href="https://resimyukle.xyz/resim/ONKxW9"><img src="https://i.resimyukle.xyz/ONKxW9.png" /></a>
### 6.2	MM_VER_BTN.01
<a href="https://resimyukle.xyz/resim/Wc5KAL"><img src="https://i.resimyukle.xyz/Wc5KAL.png" /></a>
### 6.3	MM_ADLG.01
<a href="https://resimyukle.xyz/resim/1aQ410"><img src="https://i.resimyukle.xyz/1aQ410.png" /></a>
### 6.4	MM_ADLG.02
<a href="https://resimyukle.xyz/resim/JCIO5c"><img src="https://i.resimyukle.xyz/JCIO5c.png" /></a>
### 6.5	AD_UPD_BTN.01
<a href="https://resimyukle.xyz/resim/PNPzPH"><img src="https://i.resimyukle.xyz/PNPzPH.png" /></a>
### 6.6	AD_APP_BTN.01
<a href="https://resimyukle.xyz/resim/G4TVI3"><img src="https://i.resimyukle.xyz/G4TVI3.png" /></a>
### 6.7	AD_UP_EMP_BTN.01
<a href="https://resimyukle.xyz/resim/M9SxGb"><img src="https://i.resimyukle.xyz/M9SxGb.png" /></a>
### 6.8	AD_DEL_EMP_BTN.01
<a href="https://resimyukle.xyz/resim/bLT9KG"><img src="https://i.resimyukle.xyz/bLT9KG.png" /></a>
### 6.9	AD_MATCH_RATE_BTN.01
<a href="https://resimyukle.xyz/resim/TO74JL"><img src="https://i.resimyukle.xyz/TO74JL.png" /></a>
### 6.10	  P_REG.01
<a href="https://resimyukle.xyz/resim/SdzUOb"><img src="https://i.resimyukle.xyz/SdzUOb.png" /></a>
### 6.11	  P_UPD.01
<a href="https://resimyukle.xyz/resim/3Q1f9R"><img src="https://i.resimyukle.xyz/3Q1f9R.png" /></a>
### 6.12	 P_APP.01
<a href="https://resimyukle.xyz/resim/U3OzA3"><img src="https://i.resimyukle.xyz/U3OzA3.png" /></a>
### 6.13	P_APP.02
<a href="https://resimyukle.xyz/resim/b3xGBx"><img src="https://i.resimyukle.xyz/b3xGBx.png" /></a>
### 6.14	  P_UPD_EMP.01
<a href="https://resimyukle.xyz/resim/e987zI"><img src="https://i.resimyukle.xyz/e987zI.png" /></a>
### 6.15	  P_DLT.01
<a href="https://resimyukle.xyz/resim/7Nzx2d"><img src="https://i.resimyukle.xyz/7Nzx2d.png" /></a>
### 6.16	F_REC.01
<a href="https://resimyukle.xyz/resim/7VCfCU"><img src="https://i.resimyukle.xyz/7VCfCU.png" /></a>
### 6.17	F_REC.02
<a href="https://resimyukle.xyz/resim/aMB9B5"><img src="https://i.resimyukle.xyz/aMB9B5.png" /></a>
### 6.18	I_REC.01
<a href="https://resimyukle.xyz/resim/P1JIAH"><img src="https://i.resimyukle.xyz/P1JIAH.png" /></a>
### 6.19	I_REC.02
<a href="https://resimyukle.xyz/resim/P8HJBV"><img src="https://i.resimyukle.xyz/P8HJBV.png" /></a>




