# Requirements Document

# Hiring Registration System

# 1 Introduction


## 1.1 Purpose
Requirements Document (henceforth known as RD) 1.0 describes the functionality of a software system that consolidates applicant tracking, creation of job listings and application management. The client has found previous application tracking systems to be cumbersome.


## 1.2 Project Scope

The scope of this project is to create an initial software platform for the launch of Hire Wire. Development of the application will cover the core functionality, and high priority functional requirements, while paving the way for future development of lower priority features. Non-functional requirements such as a clean codebase and high-quality documentation are essential for future extensions to the product.


## 1.3 Glossary of Terms
| Term | Description |
| ---- | ------------|
| Job Listing | A job opening that currently accepts applications to fill. |
| Admins | Senior managers in a company who have the authority to create and manage credentials of HR managers |
| Applicants | Users with an interest to search for and/or apply to job listings |
| HR manager | Users who can create job listings and can approve/decline applicants |


## 1.4 References


## 1.5 Overview

RD 1.0 begins by providing an overall description, included in this section is: the Product Perspective, the Product Features, User Classes and Characteristics, Operating Environment, Design and Implementation Constraints, and Assumptions and Dependencies. Secondly, RD 1.0 overviews the Functional Requirements of the system, covering four requirements: View Job Listings, Apply to Jobs (Applicants); View All Applications, Approve Applications, Create Job Listings (Admins). Next, the External Interface Requirements section defines requirements for the User Interface, the Hardware Interface, the Software Interfaces, and the Communication Interfaces.
Non-Functional Requirements follows, defining Performance Requirements, Safety Requirements, Security Requirements, and Software Quality Attributes. Finally, an Appendix list that includes requirements that have yet to be defined, that will be included in RD 1.1.

# 2 Overall Description


## 2.1 Product Perspective


The HR system (Hiring Registration System) software being developed improves upon the existing system at HiveWire. The perspective for the solution is as follows:

The product will expand the current HR system by adding registration and login portals for employers and applicants.
The product will consolidate all the existing applicant forms on the HR system onto a job postings dashboard where applicants can submit their documents.
The product will extend the current HR system with a dashboard for employers to post and manage job listings.



## 2.2 Product Features
Employers will be able to easily create, post, and manage job listings. The posting can include details such as job title, description, and company information.
Employers will have the ability to review and manage job postings, including viewing applicant information and taking action such as accepting or declining specific applications.
Applicants will have access to a dashboard displaying job postings. They can filter the job postings. Applicants can submit an application filling out a form with their name, contact details, employment background, and resume for the specific job.
Applicants will be able to track the progress of their applications, including the status of the posting they have applied to.
A strong user interface and user experience for both applicants and employers in order to make the system more intuitive and efficient to use.


## 2.3 User Classes and Characteristics
Three types of user classes will be using the system. Each user class type will use different product functions and have separate security and privilege levels. Each user class type is important to satisfy. 
### 2.3.1 Applicants
The primary users of the product are applicants. They will be able to access the applicant portal with the job posting dashboard, and have the ability to filter through the job postings, submit their application documents, and manage their applications. Applicants can also monitor their application progress. Applicants have the lowest privilege level of all user class types and they will only have access to their own applications. 
### 2.3.2 Employer’s Human Resources
The employer’s human resources team will have access to the employer portal with the job postings and applicants dashboards. They will use the HR system to review and manage job postings and applications submitted for each posting. They will also manage the applicant's progress. They have a medium privilege level and will only have access to job postings for their own company. 
### 2.3.3 Administrator 
The administrator will have access to the applicant and employer portals. They have a high privilege level and will have access to all job postings for each company and can manage all user accounts including human resources and applicants. Administrators can also manage applications listed under an applicant or job posting. 

## 2.4 Operating Environment
Hardware platform: The application must be web based, and must be flexible between all mobile and computer platforms.
Operating system and version: The web application must run on any operating system with a web browser.  
Browser: The application must support the browsers listed below:
* Chrome
* Firefox
* Microsoft Edge
* Safari
## 2.5 Design and Implementation Constraints
Hardware Restrictions
The client asked for the system to be a web application that can be accessed on computer and mobile devices. 

Data Storage
Data will be stored in a low-cost, cloud deployed document database, such that an easy transfer of knowledge can be performed at the end of the development lifescycle.

Security Considerations
The client requested that users must register with an email and password to login to the application. They must have multi-factor authentication with their email and phone number set up upon registering. 

System Maintenance
The developers working for the client are responsible for maintaining and further developing the released product. 

## 2.6 Assumptions and dependencies
### 2.6.1 Assumptions

OS Considerations
All clients will use Chromium based web browsers

Internet Connection
Each client will have access to a stable internet connection

Account Creation
Only HR clients will have an account and only one admin will be created.

### 2.6.2 Dependencies
The service is dependent on the external OpenAI service API for the Smart Search feature.

# 3 System Features
## 3.1 View Job Listings
### 3.1.1 Description and Priority
All user groups must be able to view all the jobs that are created and available. The interface is the gateway for all other features in the app and is of
high priority.
### 3.1.2 Functional Requirements
REQ-1-1: Each job listing must be listed to the user in ascending attributes such as date posted, number of applicants.

REQ-1-2: Each job listing must have a job title in the listing.

REQ-1-3: Each job listing  must have a unique identification number.

REQ-1-4: Jobs should have a 'Start Date' and 'Location'

REQ-1-5: Each job listing must display the company title.

## 3.2 Apply to Jobs (Applicants)
### 3.2.1 Description and Priority
Job applicants must be able to apply to jobs that they wish to apply to. This feature is very important to job applicants and is of high priority.
### 3.2.2 Functional Requirements
REQ-2-1: Each applicant must be able to upload their resume details.

REQ-2-2: Each applicant must fill in basic information such as First Name, Last Name, email, etc to the application.

REQ-2-3: Each applicant must be able to submit their application once the required information is filled.

REQ-2-4: Each applicant must be able to sign-in.

REQ-2-5 Each applicant must be able to delete their personal information upon request.

## 3.3 View All Applications
### 3.3.1 Description and Priority
Applicants must be able to view the  jobs that they wish to apply to. This feature is very fairly important to job applicants and is of medium priority
### 3.3.2 Functional Requirements
REQ-3-1: Each admin must be able to view all the applications for a particular job.

## 3.4 Approve Applications
### 3.4.1 Description and Priority
HR managers must be able to approve or decline received applications for a job listing. This feature is of medium priority
### 3.4.2 Functional Requirements
REQ-4-1: Each HR manager must be able to approve or decline applications. A button
to “Reject All” applications other than approved applications should also be included.

REQ-4-2: Each HR manager can only approve applications based on the number of available roles for a job listing. 

## 3.5 Manage Job Listings (HR managers)
### 3.5.1 Description and Priority
HR managers can create, update or delete job listings. This feature is of high priority.
### 3.5.2 Functional Requirements
REQ-5-1: Each HR manager must be able to create job listings.

REQ-5-2: Each HR manager must be able to manage created job listings.

REQ-5-3: Each HR manager must be able to delete job listings based on preference or when filled.

## 3.6 Create & Manage manager credentials (Admins)
### 3.6.1 Description and Priority
Admins can create, update or delete manager credentials. This feature is of high priority.
### 3.6.2 Functional Requirements
REQ-6-1: Each Admin must be able to create manager credentials.

REQ-6-2: Each Admin must be able to delete created manager credentials on preference.

REQ-6-3: Each Admin will have a default login credential hardcoded in application.

REQ-6-4 Each Admin will be directed to a custom page upon login.

## 3.7 Login (HR managers)
### 3.7.1 Description and Priority
HR managers can login via their credentials to view job listings. This feature is of high priority.
### 3.7.2 Functional Requirements
REQ-7-1: Each HR manager must be able to login via their credentials to access applications.

REQ-7-2 Each HR Manager will be directed to a custom page upon login.

## 3.8 Smart Search
### 3.8.1 Description and Priority
Applicants can use the smart search feature that will be able to recommend similar jobs to those they have applied. 
### 3.8.2 Functional Requirements
REQ-8-1: Smart search will recommend jobs that are similar to the ones already applied using AI.

REQ-8-2: A user should be able to filter the listings based on attributes such as
company, position.

REQ-8-3: A user should be able to filter the listings based on keyword in the posting.
(Low priority).

# 4 External Interface Requirements


## 4.1 User Interfaces
The system will have different user interfaces for the three user classes of applicants, employers, and administrators. The user interface will be designed to meet the usability factors of ease of learning, understandability, ease of remembering, and task efficiency. The navigation menu and notification bell will be accessible from each page. A notification bell is used to notify the user when new notifications are received. 


The style guide for the dashboard will be similar to that used by the popular employment-focused social media platform LinkedIn. The colors scheme will be blue, black and white as shown in Figure 1. The font to be used on the web application will be Open Sans, a highly readable and user friendly font style. 

![Color style guide inspired by the design of LinkedIn.](colorstyle.png)

Figure 1. Color style guide inspired by the design of LinkedIn. 


Screen layouts for the product are standard computer monitor display aspect ratios and standard smartphone screen sizes. The product is a responsive design web application that will automatically adapt to the screen size of the device being used. The interface will not utilize keyboard shortcuts. Error messages will be displayed through a bubble notification at the top of the page. The error message will remain on the page for 10 seconds before it fades, unless the user clicks the close button. The error message itself will be concise and informative.   


## 4.2 Hardware Interfaces
The product will be implemented to run on computers and mobile devices with a browser. 
## 4.3 Software Interfaces
The database used by the product is MongoDB Atlas, a low-cost, cloud deployed document database. The database will store information on login credentials, companies, applicants, job posting details, and applications. The product will interface with the user’s email or mobile phone for the purposes of multi-factor authentication. 

## 4.4 Communications Interfaces
The frontend interface can utilise the backend APIs to query and display job listings, and convey user actions (eg: applicant applying to jobs, admin deleting a job etc) to the backend.  
Additionally, the smart search feature in the backend will connect to APIs that can leverage AI to assist in the search and adapt functionality.

# 5 Other Non Functional Requirements


## 5.1 Performance Requirements
The performance requirements for this product require moderately high speed and low failure rates. The system must be up and running 7 days a week with a 99.9% uptime throughout the year (~10 hours of downtime). The system should have a minimum capacity for up to 10 users at any given time. Performance requirements can be considered “nice to have” compared to the high priority feature requirements outlined in section 3, and further non-functional requirements outlined in sections 5.2 and 5.3.


## 5.2 Security Requirements
The safe and secure storage of user information is a high priority requirement. Servers must be located within Canada and stored data must abide by federal and provincial privacy laws. Data storage and data transfer must conform to industry standard security protocols. Data must only be available to members of the correct user-class.


## 5.3 Software Quality Attributes

Users must be able to easily navigate the user interface, so usability is a high priority. Similarly, learnability is a high priority. Users must be able to quickly become familiar with the interface, features, and common workflows. In addition to user-centric quality attributes, the software must be designed using SOLID principles, such that it can be easily extended and modified by another development company in the future. This is due to the tight timeline, limited budget, and list of low priority functional requirements.



# 6 Other Requirements
	
## 6.1 Localization

The web app should be able to run on any device which uses a standards-compliant browser, including all smart phones, tablets, and PC’s. It should function in any standard browser, such as Chrome, or Firefox. The product should be available in English, one of Canada’s official languages.


## 6.2 Source Code and Deployment

All source code, data, and deployment systems must be stored in a single accessible repository, such that future development teams can continue extending the system. Deployment must be done though CI/CD on GitHub, and any cloud infrastructure must be described with infrastructure as code. This is important as there will be future work to the system outside of the initial project scope.

