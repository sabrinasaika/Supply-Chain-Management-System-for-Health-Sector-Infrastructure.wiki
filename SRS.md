# Software Requirements Specification
# for
# Supply chain management system for Health-Sector Infrastructure

***


### **Prepared by:**

Sabrina Saika (17511036)

Suporna Mahjebin Medha (17511092)

Yasin Billah (17511099)



_Bangladesh University of Professionals (BUP)_

_ICT Project Management Lab(ICE-4202)_

13 December,2020


# **Chapter 1**

***

## **Introduction**

***


Supply chain management of health sector is a challenging task for the Health Ministry/DGHS as there is no central system to manage it. Due to pandemic “ Covid-19”, the management of supply chain has become more difficult. For better management of supply chain, an online system can be implemented which will centrally manage the supply chain for all the government hospitals for the Health Ministry/DGHS.


### **1.1 Purpose**

Purpose of Software Requireents Specification (SRS) is to describe the specification and description of our project” Supply chain management system for Health Sector Infrastructure”. This Software Requirements Specification illustrates, in clear terms, the system’s primary uses and required functionality so that the next developers can easily understand what we did and how to change anything if it is required. Our goal of this software is to create a centralized system to manage supply chain for all government hospitals. Supply chain management of health sector is very laborious task and managing all hospitals together is very difficult. Using this system hospitals will be able to easily manage products or services and expenses and can apply for products and expenses through this system. On the other hand, Health Ministry/DGHS can easily monitor the hospitals and their expenses to better manage the supply chain.


### **1.2 Intended Audience**

This Software Requirements Specification(SRS) is designed for :-

• Developers

• Project Testers

• Marketing Department

• Health Ministry/DGHS

• Hospital Administrators

• Accounting team

• Management team

• Quality control team

• Purchase team


### **1.3 Intended Use**

**• Developers:**

Developers can use this SRS to easily understand what’s the project about, which part they should focus more on, which part to improve, and find if there is any scope to add new features or functions for any upgrade.

**• Project Testers:**

Testers can use this SRS to test the software as per requirements. This will make the testing more organised as from SRS, testers can easily get the idea where to look and what error or bug they should be looking for.

**• Marketing Department:**

Marketing department can use this SRS to get an idea about what they are going to promote and what are the features of this project and how this features will help the clients or users.

**• Users(Health Ministry/DGHS/Hospital Administrators/Accounting team/ Management team/Quality control team/Purchase team):**

Users can use this SRS to understand the features and to know which part is designed for them and how the features will help them.


### **1.4 Product Scope**

This software will be a centralized system to manage supply chain for all government hospitals. It has three subsystems- Storage Management Subsystem, Staff Management Subsystem, Monetary management Subsystem.

Benefits of this web application:

1. Health Ministry/DGHS can use this system to monitor all government hospital expenses.
2. Hospital Administrators can use this system to monitor their hospital expense and manage them.
3. Accounting team can use this system to entry budget.
4. Management team can manage products,staffs and monetary.
5. Purchase team can entry the purchased product so that quality control team can process further.
6. Quality control team can remove the products from the database that is not passed in the quality
checking.

Objective of this web application:

The software will serve as a centralized system for all government hospitals to manage supply chain.

Goals of this web application:

1. Our goal is to ensure that, the supply chain management can be managed and monitored easily and centrally.
2. Hospitals can get their desired expenses and products within time without trouble.
3. It will also eliminate unnecessary cost and the scope of corruption can be eliminated.


### **1.5 Risk Definition**

1. The system should maintain secure database. Manipulation of data will fail to serve the purpose of the system.
2. General people should not have access to the software. It will cause security issue.
3. For unstable network connection, update of information will be disrupted.
4. Too many server request is not controllable for the server.
5. Too much user at a same time can cause server traffic.


# **Chapter 2**

***

## **Overall Description**

***

This software aims to provide a centralized management of supply chain for government hospitals. It has three subsystems - Hospital Monetary management subsystem, Hospital storage management subsystem, Hospital staff management subsystem.
Hospital Monetary management subsystem deals with allocating budget to hospitals, requesting purchase for hospitals from allocated budget, entering purchased product, monitoring overall expenses, applying for funding and products.
Hospital storage management subsystem deals with entry products to hospital’s inventory, monitoring products and removing products from hospital’s inventory that are expired, used and damaged.
Hospital staff management subsystem deals with registering new staff and unregistering resigned staff.


### **2.1 User Classes and Characteristics**

This web based application helps to manage government hospitals centrally . It has three subsystems managed by the following user classes:

**• Health Ministry/DGHS:**

Health Ministry/DGHS can use this system to monitor all government hospital expenses and manage them centrally so that there can’t be any scope of corruption.

**• Hospital Administrators:**

Hospital Administrators can use this system to monitor their hospital expenses and manage products or services.

**• Accounting team:**

Accounting team can use this system to monitor all government hospital expenses and can enter annual budget approved by the Health Ministry/DGHS.

**• Management team:**

Management team can manage the three sub-systems- Storage Management Subsystem, Staff Management Subsystem, Monetary Management Subsystem. In storage management subsystem they can entry product and remove product. In staff management subsystem they can register staff and unregister staff. In monetary management subsystem they can request purchase.

**• Purchase team:**

Purchase team can entry the purchased product so that quality control team can process further.

**• Quality control team:**

Quality control team can remove the products from the database that is not passed in the quality checking.

### **2.2 User Needs**

**• Understandable language:** The user may have problem understanding language [English/Bengali]. For this, the users will be given the option to change the language so that they can use the web app easily.

**• Easily understandable software structures:** The web app will be arranged in such a way that the users find this app very user friendly.

**• Secure system :** To secure valuable database and users’ identity, at first they have to register [name, address, NID, email, contact number, picture, finger print, 2/3 secret questions]. This process will be done only by the admin. After the registration is completed, he/she must log in.

**• Training:** Users need training before using this software as this software is made for specific users.

**• Search:** This is an important and useful function for a user. Using this, a specific product or purchase
information can be found.


### **2.3 Operating Environment**

Operating environment of Supply Chain Management System for Health-Sector Infrastructure is as listed
below:

• Operating system: Any kind of OS which supports browsing.

• Database: SQLite/Xampp

• Platform: Java

• Software: IntelliJ IDEA


### **2.4 Constraints**

• The developed system must work in windows, macOS and Linux.

• The implementation language must be in Java.

• This problem must be solved in 6 months with the given amount.

• User’s current training/education level must be given.


### **2.5 Assumptions**

• The users can understand English/Bengali language.

• The users have moderate laptop or desktop and updated software.

• PC with sufficient RAM and ROM will be providing the best performance as data collections and moderations depends on the RAM and ROM amount and data transmission speed.

• Proper browser should be used for the web app and a stable internet connection is required.

• Users have some basic ideas of operating this kind of software.


# **Chapter 3**

***

## **Requirements**

***


### **3.1 Functional Requirements**

1. **As a user**

**I want to** login to the system

**So that,** i can be benefited from the system.

• Confirmation:

– User gives credentials to log in.

**(a) Success**- valid user logged in and refer to home page

• “Remember me” ticked – store cookie/automatic login next time.

• “Remember me” not ticked – force login next time.

**(b) Failure-** display message:

• “Email address in wrong format”

• “Incorrect user name, please try again”

• “Incorrect password, please try again”

• “Service unavailable – please try again later”

**3.1.1 Hospital Monetary management subsystem perspective**


1. **As an accounting team member**

**I want to** entry annual budget assigned by Health Ministry/DGHS

**So that,** hospitals can know the annual budget.

• Confirmation:

– Accounting team logs the annual budget in the system.

**(a) Success**

• Acknowledge annual budget entry.

**(b) Failure**

• Any field left blank, show error : All the fields must be filled up.

• Internet connection lost, show error: Please check your internet connection.

2. **As a storage management team member**

**I want to** request purchase

**So that,** the shortage of medicines, medical devices or equipment or a new facility that needs to be constructed can be fulfilled.

• Confirmation:

– Storage management team forwards requirement details.

**(a) Success**

• Purchase team is provided with requirement details.

**(b) Failure**

• Any field left blank, show error : All the fields must be filled up.

• Internet connection lost, show error: Please check your internet connection.

3. **As a purchase team member**

**I want to** add products details and payment details in the system that are purchased.

**So that,** products that are purchased can be updated in the system and the Health Ministry/DGHS and other involved teams are provided with transaction details.

• Confirmation:

– Purchase team logs product and transaction detail.

**(a) Success**

• Acknowledge products and transaction details entry from Purchase team.

• Notify Ministry/DGHS, other involved teams about completion of transaction.

**(b) Failure**

• Internet connection lost, show error: Please check your internet connection.

• Any field left blank, show error : All the fields must be filled up.

4. **As a hospital administrator**

**I want to** monitor expenses

**So that,** I can control the expenses centrally.

• Confirmation:

– Expenses can be monitored centrally and will show if the expenses for the respective facility has been paid or not.

**(a) Success**

• System acknowledges necessary purchase documents.

**(b) Failure**

• Internet connection lost, show error: Please check your internet connection.

• Any field left blank, show error : All the fields must be filled up.

5. **As a hospital administrator**

**I want to** apply for funding and products

**So that,** I can fulfill the need of my hospital.

• Confirmation:

– System validates fund requirement claim or product supply prerequisites.

– System warns respective team of any discrepancy found.

– System forwards request to Ministry/DGHS

– System notifies respective team of Ministry/DGHS’s response

– System notifies respective team about forwarded funding or shipped products.

– System confirms Ministry/DGHS about successful product shipment.

(a) **Success**

• System acknowledges necessary documents from Health Ministry/DGHS and funding/supply information from respective teams.

(b) **Failure**

• Internet connection lost, show error: Please check your internet connection.

• Any field left blank, show error : All the fields must be filled up.

**3.1.2 Hospital Storage management subsystem perspective**

1. **As a storage management team member**

**I want to** entry products

**So that,** the shipped product can be recorded in the system.

• Confirmation:

– Storage management team logs product records in the system.

**(a) Success**

• Acknowledge updates in inventory statistics and their usage and status can be monitored.

**(b) Failure**

• Internet connection lost, show error: Please check your internet connection.

• Any field left blank, show error : All the fields must be filled up.

2. **As a quality control team member**

**I want to** enlist the products

**So that,** the damaged, expired or no longer necessary products can be identified.

• Confirmation:

– Quality control team can identify the products that are expired, banned or not necessary.

**(a) Success**

• Enlisted products are now ready to be removed from storage.

**(b) Failure**

• Internet connection lost, show error: Please check your internet connection.


**3. As a storage management team member**

**I want to** remove products

**So that,** the products that are used, expired or no longer required can be removed from the system.

• Confirmation:

– Storage management team removes product records from the system.

**(a) Success**

• Acknowledge updates in inventory statistics and their usage and status can be monitored.

**(b) Failure**

• Internet connection lost, show error: Please check your internet connection.


**3.1.3 Hospital Staff management subsystem perspective**

1. **As a staff management team member**

**I want to** register new staff in the system

**So that,** staff’s information can be recorded in the system so that role can be assigned.

• Confirmation:

– Staff management team entries new staff into the system.

– New stuff verifies that his/her information is accurate.

**(a) Success**

• System activates a new staff account and updates the staff database.

**(b) Failure**

• Internet connection lost, error: Please check your internet connection.

• Any field left blank, show error : All the fields must be filled up.

2. **As a staff management team member**

**I want to** deactivate resigned staff’s account from the system

**So that**, all the unnecessary information is removed from the system.

• Confirmation:

– Staff management team deletes staff’s information from the system after the hospital staff is discharged,resigns from job,gets transferred to another hospital.

**(a) Success**

• System removes the staff account and modifies the staff database.

**(b) Failure**

• Staff information not present, show error: No match found.

• Internet connection lost, show error: Please check your internet connection.


### **3.2 Non Functional Requirements**

**Performance Requirements:**

• The system must accumulate high numbers of users without any fault.
• Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

**Security Requirements:**

• System will use secure database.

• Normal users can’t access or change any existing information.

**Error Handling:**

• OS must handle expected or unexpected errors in ways that prevent loss in information and long down time periods.

**Safety Requirements:**

• System will ensure no data is lost in case user change devices or if the user’s device is extensively damaged.

**Quality Requirements:**

• The system will be reliable, maintainable and available to it’s intended user