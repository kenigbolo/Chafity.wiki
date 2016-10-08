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

**Other scenarios:**  
4  
1. User registers on Chafity.  
2. User searches for an influencer.  
3. User sends a call request to his/her prefered influencer.  
4. User tries paying with his credit card
5. Payment fails.  
6. User is notified of it and is asked to try again.  

6  
1. User registers on Chafity.  
2. User searches for an influencer.  
3. User sends a call request to his/her prefered influencer.  
4. User pays with his credit card.  
5. Influencer gets a call request.  
6. Influencer rejects the request.  
7. User is refunded his payment.  
8. User is notified of rejection.  

7  
1. User registers on Chafity.  
2. User searches for an influencer.  
3. User sends a call request to his/her prefered influencer.  
4. User pays with his credit card.  
5. Influencer gets a call request.  
6. Influencer accepts the request and schedules a call.  
1. User rejects scheduled time  
2. Influencer is notified of user's rejection  
7. Influencer reschedules the call time.  
7. User accepts the new rescheduled time.  
8. Influencer gets notified of users acceptance.  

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

**Other scenarios**

1. Influencer accepts message request.  
2. Processing the payment fails.
2. Charity organization is notified about the problem.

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
