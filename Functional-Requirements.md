## Functional Requirements
**1. The website offers the option to sign up through the default registration or by making a LinkedIn account.**

**2. The website allows users with a LinkedIn account to login.**

**3. The website allows users to search for other users through the search tool. Users can be searched by name or company and search can be filtered by influencer's:**
* Location
* Spoken languages
* Industry
* Interests
* Charity used
* Company size(not sure what it exactly means)
* Years of experience


**4. The website allows users to call other users if the messenger pays money if needed.**

**5. The website displays sent messages to the user who recieves them and the reciever either responds or does not.**

**6.The website allows passive charity account to be created, which do not send or recieve messages, the charities collect donations that are made when users communicate with eachother.**

**7. The website has a default administrative account that is controlled by the webmaster and allows the admin to**
* Remove other users from the site
* Tag users as influencers aka verify identities.
* See all messages that is sent within the website
* Verify and confirm charities

**8. User has to be able to set the amount the caller has to pay for the call.** 

**9. User has to be able to see most popular charity organizations.**

**10. User has to be able to search charity organization if desired organization is not amongst most popular ones.**

**11. User has to be able to choose charity organisation the money will be donated to.**

**12. User has to be able to send other users requests to schedule call.**

**13. User has to be able to respond to call requests with proposed call time.**

**14. User has to be able to accept or reject scheduled call time.**

**15. User must be able to change their prefferences (edit user profile).**

**16. User has to be able to leave his/her phone number for portal.**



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
