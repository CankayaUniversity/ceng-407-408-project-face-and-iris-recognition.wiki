  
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
<img src="https://i.hizliresim.com/jyOoVG.png">

## 1.2	Overview
<p align="justify">The use case of Biometric Identification based on Face and Iris Recognition’s system employees namely workers, and also the FIRec system has a employees’ face and iris features and admin which had been determined in SRS document will be tested.</p>

## 1.3	Scope
<p align="justify">This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan.</p>

1.4Terminology

<img src="https://i.hizliresim.com/76n4vm.png">

	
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

<img src="https://i.hizliresim.com/76n4LP.png">
<img src="https://i.hizliresim.com/BLQkdV.png">
<img src="https://i.hizliresim.com/1JWXbY.png">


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

<img src="https://i.hizliresim.com/1JWXWY.png">


## 5.3	Face and Iris Recognition System

### 5.3.1	Subfeatures to be tested
### 5.3.1.1	Face Recognition System
After giving image to face recognition system, it will verify or reject the image.
### 5.3.1.2	Iris Recognition System
After giving image to iris recognition system, it will verify or reject the image.

### 5.3.2 Test Cases

<img src="https://i.hizliresim.com/VrnbWP.png">
 

# 6.	Detailed Test Cases
## 6.1	MM_REG_BTN.01

TC_ID	  MM_REG_BTN.01
Purpose	Starts register page correctly.
Requirements	
Priority	Low
Estimated Time Needed	30 Sec.
Dependency	The program is executed.
Setup	The program should install on the computer.
Procedure	[A01] Select “Register” button from main menu.
	[V01] Register page will be displayed on the screen.
Cleanup	Go back to previous page.

6.2	MM_VER_BTN.01

TC_ID	MM_VER_BTN.01
Purpose	Starts verify system.
Requirements	
Priority	High
Estimated Time Needed	30 Sec.
Dependency	The program is executed.
Setup	The program should install on the computer.
Procedure	[A01] Select “Verify” button from the main menu.
	[V01] Verify process will be started.
Cleanup	Go back to previous page.
 

6.3	MM_ADLG.01

TC_ID	MM_ADLG.01
Purpose	Enter a valid password.
Requirements	
Priority	High
Estimated Time Needed	2 Minutes
Dependency	-
Setup	An admin user should be created.
Procedure	[A01] Go to login page.
	[A02] Enter the valid password for the admin.
	[A03] Click on the “Login” button.
	[V01] Observe that the login is successful and the admin page appears.
Cleanup	Exit
 

6.4	MM_ADLG.02

TC_ID	 MM_ADLG.02
Purpose	Enter an invalid password.
Requirements	
Priority	High
Estimated Time Needed	2 Minutes
Dependency	-
Setup	An admin user should be created.
Procedure	[A01] Go to login page.
	[A02] Enter the invalid password for the admin.
	[A03] Click on the “Login” button.
	[V01] Observe that “Password is invalid” error message is displayed.
Cleanup	Close admin page.
6.5	AD_UPD_BTN.01

TC_ID	AD_UPD_BTN.01
Purpose	Dislpay update page.
Requirements	
Priority	Medium.
Estimated Time Needed	1 Minutes
Dependency	Admin should login the system.
Setup	An admin user should be created.
Procedure	[A01] Select “Update” button in the admin menu.
	[V01] Update page will be displayed.
Cleanup	-
 

6.6	AD_APP_BTN.01

TC_ID	AD_APP_BTN.01
Purpose	Display approve page.
Requirements	
Priority	High
Estimated Time Needed	2 Minutes
Dependency	Admin should login the system.
Setup	An admin and employee user should be created.
Procedure	[A01] Select “Approve” button in the admin menu.
	[V01] Approve page will be displayed.
	
Cleanup	-
6.7	AD_UP_EMP_BTN.01

TC_ID	AD_UP_EMP_BTN.01
Purpose	Display update employee page
Requirements	
Priority	Medium
Estimated Time Needed	2 Minutes
Dependency	Admin should login the system.
Setup	An admin and employee user should be created.
Procedure	[A01] Select “Update an employee” button in the admin menu.
	[V01] Update an employee page will be displayed.
	
Cleanup	-
 

6.8	AD_DEL_EMP_BTN.01

TC_ID	AD_DEL_EMP_BTN.01
Purpose	Display delete employee page
Requirements	
Priority	Medium.
Estimated Time Needed	2 Minutes
Dependency	Admin should login the system.
Setup	An admin and employee user should be created.
Procedure	[A01] Select “Delete” button in the admin menu.
	[V01] Delete page will be displayed.
Cleanup	Close options menu.
6.9	GUI.DINS_BTN.01

TC_ID	GUI.DINS_BTN.01
Purpose	Display the instruction panel.
Requirements	3.2.2
Priority	Low
Estimated Time Needed	2 Minutes
Dependency	Battlefield mode should be started.
Setup	The simulation should be started and instruction panel is scripted.
Procedure	[A01] Select “Options” button.
	[A02] Select “Display Instruction” button.
	[V01] Instruction panel occurs in the screen.
Cleanup	Go back to previous page.

