Skip to content
This repository
Search
Pull requests
Issues
Gist
 @P6llusaar
 Unwatch 5
  Star 0
  Fork 0 kenigbolo/Chafity
 Code  Issues 9  Pull requests 0  Projects 1  Wiki  Pulse  Graphs
 Delete Page Page History New Page
Editing Documentation
 
Documentation
Write  Preview
h1 h2 h3      B i        Edit mode:  
Block Elements
Span Elements
Miscellaneous
Paragraphs & Breaks
Headers
Blockquotes
Lists
Code Blocks
Horizontal Rules
To create a paragraph, simply create a block of text that is not separated by one or more blank lines. Blocks of text separated by one or more blank lines will be parsed as paragraphs.

If you want to create a line break, end a line with two or more spaces, then hit Return/Enter.


# CHAFITY

## Introduction
Chafity is a charity media platform meant for networking and connecting people in order to make business as well as donate to charity. Users of this platform will define the amount that needs to be donated to their chosen charity fund when another user wishes to connect with them. Once the contact request is sent, the donation will be deducted from one’s credit card however the donation is only transferred to the charity’s bank account only when the request is accepted and contact has been made and confirmed.

## Project vision

###  What problem is the software solution going to solve?
These days we have a lot of entrepreneurs in the world who inspire millions and a lot of people would love to have a small chat with these innovative people, but there is a problem - what would the entrepreneur get out of this little conversation? Regular people would indeed pay for even a 5-minute talk on Skype but that would be morally wrong for the buisnessman to make easy money if the common man pays the entrepreneur directly. Plus there are legal/tax issues and the amount of cash needed, to motivate the entrepreneurs to use their time for an interview, would be too much for regular folks. Chafity was created so the common man would not pay the buisnessman for the interview but the money would go to charities so it could benefit the ones in need.
### Who is the customer and/or who is the user?
Basically everyone who signs up on Chafity is both a user and a customer, it depends how the new user intends to use the site for. If he/she an entrepreneur that wants to give people a chance to talk to him/her (through donating to a charity) then he/she is a regular user. A customer in our site is a user who only wants to use the site as a way to talk to buisnessmen and innovative people and the customer is willing to pay for the conversation.
### What software product is going to be delivered (e.g. a backend, a frontend, both?), and what will this software product allow its users to achieve?
The software product is a full-stack messaging website that allows its users to make monetary donations to charity organizations. The money exchanges are only one way meaning the cash goes only from the users to the charities. The site uses databases to store info about the users and their details and it also has LinkedIn integration meaning it gets information from LinkedIn's databases. The site allows its users to easily manage its functions.

## Who are we building the system for?
The system that we are building is meant for 3 main account types:
* For Influencers aka Regular Users - By Influencers we are referring to philanthropist and public figures.
* For Charities - This refers to any registered charity that meets certain criteria's to be determined by the Chafity team.
* For Entrepreneurs/Business Minded Individuals aka Customers - The general public interested in networking with philanthropists and public/business figures.

## Use Cases

#### Call Influencers
**ID:** UC1  
**Actor:** User  
**Precondition:**  
1-The user must have been registered on the platform  

**Post conditions:**
  
1. The influencer gets the message of the request  
2. The influencer can either accept or deny the request  
3. If the request is accepted then the money is reserved for the Influencers selected charity.  
4. The user gets a notification of acceptance or rejection  

**Primary scenario:**  

1. User registers on Chafity.  
2. User searches for an influencer.  
3. User sends a call request to his/her prefered influencer.  
4. User pays with his credit card.  
5. Influencer gets a call request.  
6. Influencer accepts the request and schedules a call.  
7. User accepts the scheduled time.  
8. Influencer gets notified of users acceptance.  

**Extension:**  
4  

1. Payment fails.  
2. User is nottified of it and is asked to try again.  

6  

1. Influencer rejects the request.  
2. User is refunded his payment.  
3. User is notified of rejection.  

7  

1. User rejects scheduled time  
2. Influencer is notified of user's rejection  
3. return to step 6  

##### Donate to charities  
**ID:** UC2  
**Actor:** User  
**Precondition:**  
1-The user must have legitimate credit card information  
**Post conditions:**  
1. After the influencer has accepted the request then the money is transferred to the charity.  

**Primary scenario:**  

1. Influencer accepts message request.  
2. The money is transferred to the charity’s bank account.  

**Extensions**

2

1. Processing the payment fails.
2. Charity organization is notified about the problem.
3. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)  1. Charity organization solves the problem in 14 days.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Return to primary step 2.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b) 1. Charity organization fails to solve the problem in 14 days.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Influencer is notified about the problem and asked wether he/she wants to select another organization or refund the caller.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a) 1. Influencer selects another organization.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Return to primary scenario step 2 (with new organization)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b) 1.Influencer selects to refund the caller.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Caller will be refunded.



##### Searching for Influencers  
**ID:** UC3  
**Actor:** User  
**Precondition:**  
1.The user must have been registered on the platform.  
**Post conditions:**  

1. The user gets a response for his search query  

**Primary scenario:**  

1. User searches for his preferred influenced  
2. User gets a response back from Chafity displaying the response on his query.  

**Extensions**  
2  

1. No match is found  
2. Message notifying about not finding match and suggesting to check the spelling will be displayed  

##### Synchronizing with LinkedIn  
**ID:** UC4  
**Actor:** User  
**Precondition:**  
1-The user must have a LinkedIn account.  
**Post conditions:**  

1. An account is created for the user using his/her LinkedIn details.  
2. The user will be able to login with LinkedIn  

**Primary scenario:**  

1. User registers with LinkedIn account.  
2. Chafity gets the user’s details through LinkedIn.  
3. Chafity creates an account for the user using his/her LinkedIn details. 

## Non-Functional Requirements
The purpose of the non-functional requirements (also referred to as Quality of Service by the International Institute of Business Analysts, Business Analysis body of Knowledge) is to track the necessary information required to define business, technical and non-functional requirements.  

| ID  	| REQUIREMENT CLASSIFICATION  	|  DESCRIPTION 	|
|:---	|:---	|:---	|
| NFR 1	|Security|The platform should ensure that data is protected from unauthorised access.|
| NFR 2	|Integrity|Stored data should be accurate and consistent|
| NFR 3	|Efficiency|The software should be able to store user data and execute user actions accordingly.|
| NFR 4	|Correctness|All components of the platform should be free from faults 	|
| NFR 5	|Reliability|The platform should be able to perform its required functions (e.g. user login, charity login, charity registration, user registration etc.)|
| NFR 6	|Maintainability|There should be a possibility to change the platform to deal with new technology or to fix defects depending on condition (i.e. conditions such as unforeseen compatibility complexities).|
| NFR 7	|Performance|The platform response time should be not more than 2 second on a 2 MBPS bandwidth network connection in normal times. But in case of peak hours when there is more traffic, it should respond within 3-4 seconds	|
| NFR 8	|Compatibility|The platform should be compatible with the following; Google Chrome, Mozilla Firefox, Internet Explorer, Opera, Microsoft Edge, Safari|
| NFR 9	|Dependability|The platform should be able to deliver service that justifiably can be trusted all users|
| NFR 10|Scalability|The platform should be able to increase total throughput under an increased load when resources (e.g. addition hardware) are added to the platform|
| NFR 11|Usability|Average user should be able to use main functionality with less than 10 minutes of learning.|
| NFR 12|Portability|The platform should be machine independent (i.e. the system and/or its components should be easily transferable from one environment to another.)|
| NFR 13|Access to simultaneous Users|The platform should respond to at least 1000 users simultaneously at any given time.|
| NFR 14|Availability|The platform should be available to each and every user, having a computer system with internet connection and web browser, from any part of the world. Medium availability (99.9%)|
| NFR 15|Accessibility|Information on the web portal should be clear and precise (i.e. text font size should be at least 12 and instructions written for how to navigate the page). All information in the platform should be provided in English and Estonian.|    

## Team Communication  
* Internal communication: Our major communication platforms will be through [Slack](chafity.slack.com) and our mobile phones.  
* External communication: All communication involving our client will be done via Skype and emails.  

## Project Plan  

### Roles in the project  

|FullName|Nickname|Roles|Designation|
|---|---|---|---|
|Kenigbolo Meya Stephen|Ruby Miner|Scrum/Back-end Master|Back-end/DevOps|
|Mutunda Fortunat|Batman|Team Leader|Front-end/Back-end|
|Kanarbik Kevin|AngularBS|Frontend Master|Front-end/Documentation|
|Kristjan Põllusaar|Ruby Hood|Devops Master|Front-end/DevOps|  

### Designation Descriptions 
* Team leader - ensures that the project meets the clients specification, he manages communication with the mentor and client
* SCRUM master - assigns development tasks to team members, plans the tasks for each sprint. Ensures that the tasks are completed within deadlines.
* DevOps master - ensures that there are no complications with deployment, ensures that the deployed platform is always accessible.
* Front-end master - ensures that the user experience is top-notch and that the development is done according to the mockups.  

### Work process
* We will use the Agile software development methodology called SCRUM
* For interaction with the customer regarding our solution to the task we will be using the mock-ups that can be found on [here](https://projects.invisionapp.com/share/DW88TFP98#/screens/180448294).
* We will have 2-weeks sprints. At the end of each sprint we will do a demo with our client to show our progress in the past sprint and get his feedback on it before planning the next sprint. This way we can be able to take the client's input and make adjustments when necessary.

### Development methodology: 
* **Test Driven Development** - Strict adherence to TDD in creating this platform. We believe this is the best technique to eliminate bugs (that might occur in production) early during the development phase.
* **Code Review** - The idea will be that before any branch is merged in a pull request is created and the pull request has to be reviewed by everyone before it can be merged into development. If there are comments about the pull request then those comments will have to be addressed and marked as solved before the said branch can be merged.
* **Code Coverage** - We will be using the **codecov** service for our platform. This will enable us know the extent to which our unit tests cover or code base.
* **Validation** - DevOps team will be in charge of validating all functions when pushed to live i.e. they will serve as QA team also.
* **Continuous Integration** - We will be using **TravisCI** and **CircleCI** as our major CI platforms. The badges displaying build status can be found in the Readme section of our repository root folder.   
* **Branch Merging and Pull request** - The SCRUM master will restrict access to the master branch. Master branch will only be updated from the development branch by the scrum master. The master branch will be deployed live (production) and development branch will be our staging (test) environment.   

### Scope  
All planned tasks, task estimations, task descriptions and task priority can be found on our Project Management System/Issue Tracker [here](https://trello.com/b/IkdjgKNV/chafity).

### Collaboration infrastructure
* **Version Control System:** We will be using [GitHub](https://github.com/kenigbolo/Chafity) as our VCS. 
* **Wiki:** We will make use of GitHub’s [Wiki](https://github.com/kenigbolo/Chafity/wiki) as our default Wiki and documentation page.
* **Project Management:** We will use [Trello](https://trello.com/b/IkdjgKNV/chafity) primarily as our project management platform.
* **Issue Tracker:** We will use [Trello](https://trello.com/b/IkdjgKNV/chafity) for the time being and later on switch to [Jira](https://chafity.atlassian.net)
Edit Message

Write a small message here explaining this change. (Optional)
Save Page
Contact GitHub API Training Shop Blog About
© 2016 GitHub, Inc. Terms Privacy Security Status Help