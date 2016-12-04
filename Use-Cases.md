## Use Cases

#### Call Influencers who accepts
**ID:** UC1  
**Actor:** User  
**Precondition:**  
1-The user must have been registered on the platform  

**Post conditions:**
  
1. [The influencer gets the message of the request](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959831).
2. [The money is reserved for the Influencers selected charity.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959831)  
3. [User gets notified of users acceptance.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959831)   

**Primary scenario:**  

1. [User registers on Chafity.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959829)  
2. [User searches for an influencer.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959710)  
3. [User sends a call request to his/her prefered influencer.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197960016)  
4. User pays with his credit card.  
5. [Influencer gets a call request.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197960016)  
6. [Influencer accepts the request and schedules a call.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959825)  
7. [User accepts the scheduled time.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197960034)  
8. [Influencer gets notified of users acceptance.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959831)  

**Other scenarios:**  
___
1. User registers on Chafity.  
2. User searches for an influencer.  
3. User sends a call request to his/her prefered influencer.  
4. User tries paying with his credit card
5. Payment fails.  
6. User is notified of it and is asked to try again.  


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
3. Charity organization is notified about the problem.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)  1. Charity organization solves the problem in 14 days.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Return to primary step 2.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b) 1. Charity organization fails to solve the problem in 14 days.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Influencer is notified about the problem and asked wether he/she wants to select another organization or refund the caller.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a) 1. Influencer selects another organization.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Return to primary scenario step 2 (with new organization)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b) 1.Influencer selects to refund the caller.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Caller will be refunded.



##### Searching for Influencers or Charities  
**ID:** UC3  
**Actor:** User  
**Precondition:**  
1.The user must have been registered on the platform.  
**Post conditions:**  

1. The user gets a response for his search query  

**Primary scenario:**  

1. [User searches for his preferred influenced](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959710)  
2. [User gets a response back from Chafity displaying the response on his query.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959720)  

**Extensions**  
  
1. User searches for his preferred influencer or charity  
2. No match is found  
3. Message notifying about not finding match and suggesting to check the spelling will be displayed
4. If user searched for charity, then the site gives an option to suggest the missing charity  

##### Synchronizing with LinkedIn  
**ID:** UC4  
**Actor:** User  
**Precondition:**  
1-The user must have a LinkedIn account.  
**Post conditions:**  

1. An account is created for the user using his/her LinkedIn details.  
2. The user will be able to login with LinkedIn  

**Primary scenario:**  

1. [User registers with LinkedIn account.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959942)  
2. Chafity gets the user’s details through LinkedIn.  
3. Chafity creates an account for the user using his/her LinkedIn details. 

**Other scenarios:**

1.User is notified that there is problem with synchronizing with LinkedIn.
2.User tries again.


#### Make default account
**ID:** UC5

**Actor:** User  

**Precondition:**
1- No preconditions necesarry  
**Post conditions:**  

1. An account is created for the user using the data that he/she entered to the system
2. The user can use his default account to login into Chafity, using the email address and password that he entered when prompted.

**Primary scenario:**  

1. [User presses the register button on the landing page](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959829)
2. [Chafity is asked information (email,password,Location,company,job,mobile number,years of experience)](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959844)
3. [Chafity creates an account for the user using the details he manually entered himself.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959847)

___


#### Create Charity account
**ID:** UC6

**Actor:** Admin  

**Precondition:**
1- Admin account is logged in 
**Post conditions:**  

1. The Charity account is created.
2. Ifluencers can choose the new Charity account as the Charity that collect donations from calls.

**Primary scenario:**  

1. The Charity gets in contact with the administrator to create its own account.
2. The Charity forwards its name, registration number, aadress, bank details that are necesarry in the account creation process.
3. The admin creates the Charity account after verifying the legitimacy of the Charity.


#### Call Influencers who rejects
**ID:** UC7  
**Actor:** User  
**Precondition:**  
1-The user must have been registered on the platform  

**Post conditions:**
  
1. [The influencer gets the message of the request](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959831).
2. The user gets a notification of rejection

**Primary scenario:**  

1. [User registers on Chafity.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959829)  
2. [User searches for an influencer.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959710)  
3. [User sends a call request to his/her prefered influencer.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197960016)  
4. User pays with his credit card.  
5. [Influencer gets a call request.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197960016)  
6. [Influencer rejects the call.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959935)
7. User is refunded his payment.  
8. User is notified of rejection. 
**Other scenarios:**  
___
1. User registers on Chafity.  
2. User searches for an influencer.  
3. User sends a call request to his/her prefered influencer.  
4. User tries paying with his credit card
5. Payment fails.  
6. User is notified of it and is asked to try again.  


#### Reschedule
**ID:** UC8 
**Actor:** User  
**Precondition:**  
1-The user must have been registered on the platform 
2-The influencer must have accepted the call

**Post conditions:**
  
1. [The influencer gets the message of the request](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959831).
2. [The money is reserved for the Influencers selected charity.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959831)  
3. The user gets a notification of acceptance  
4. The user requests a reschedule.
5. The influencer and user accept the new scheduled time

**Primary scenario:**  

1. [User registers on Chafity.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959829)  
2. [User searches for an influencer.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959710)  
3. [User sends a call request to his/her prefered influencer.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197960016)  
4. User pays with his credit card.  
5. [Influencer gets a call request.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197960016)  
6. [Influencer accepts the request and schedules a call.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959825)  
7. User sends a message asking for a different call time 
8. Influencer and user find a more fitting call time.
9. [Influencer gets notified of users acceptance.](https://projects.invisionapp.com/share/MP8ZY3XYR#/screens/197959831)  

**Other scenarios:**  
___
1. User registers on Chafity.  
2. User searches for an influencer.  
3. User sends a call request to his/her prefered influencer.  
4. User tries paying with his credit card
5. Payment fails.  
6. User is notified of it and is asked to try again.  
