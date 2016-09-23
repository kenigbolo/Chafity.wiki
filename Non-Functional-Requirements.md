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
| NFR 8	|Compatibility|The platform should be compatible with the following; Google Chrome 31.0 and above, Mozilla Firefox 30 and above, Internet Explorer 10 and above, Opera 2013 and above, Microsoft Edge 21 and above, Safari 9.13 and above|
| NFR 9	|Dependability|The platform should be able to deliver service that justifiably can be trusted all users|
| NFR 10|Scalability|The platform should be able to increase total throughput under an increased load when resources (e.g. addition hardware) are added to the platform|
| NFR 11|Usability|A user should be able to learn to operate, prepare inputs for and read outputs from the system and its components with ease.|
| NFR 12|Portability|The platform should be machine independent (i.e. the system and/or its components should be easily transferable from one environment to another.)|
| NFR 13|Access to simultaneous Users|The platform should respond to at least 1000 users simultaneously at any given time.|
| NFR 14|Availability|The platform should be available to each and every user, having a computer system with internet connection and web browser, from any part of the world. Medium availability (99.9%)|
| NFR 15|Accessibility|Information on the web portal should be clear and precise (i.e. text font size should be at least 12 and instructions written for how to navigate the page). All information in the platform should be provided in English and Estonian.|    

## Technologies used  
* Ruby version 2.2.1 and above  
* Rails 5.0.0  
* Heroku   

#### Database  
1. SQLite in development environment  
2. PostgreSQL 9.5.4 in production environment