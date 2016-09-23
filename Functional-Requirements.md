## Functional Requirements
**1. The website offers the option to sign up through the default registration or by making a LinkedIn account.**

**2. The website allows users with a LinkedIn account to login.**

**3. The website allows users to search for other users through the search tool. Users can be searched by name or company.**

**4. The website allows users to message other users if the messenger pays money if needed.**

**5. The website displays sent messages to the user who recieves them and the reciever either responds or does not.**

**6.The website allows passive charity account to be created, which do not send or recieve messages, the charities collect donations that are made when users communicate with eachother.**

**7. The website has a default administrative account that is controlled by the webmaster and allows the admin to**
* Remove other users from the site
* Tag users as influencers aka verify identities.
* See all messages that is sent within the website
* Verify and confirm charities

**8. The user has to be able to set the amount the caller has to pay for the call.** 

**9. The user has to be able to choose charity organisation the money will be donated to.**

**10. The user has to be able to send other users requests to schedule call.**

**11. The user has to be able to respond to call requests with proposed call time.**

**12. The user has to be able to accept or reject scheduled call time.**



## Use Cases

### Message to Influencers  
**ID:** UC1  
**Actor:** User  
**Precondition:**   
    1. The user must have been registered on the platform  
**Post conditions:**   
1. The influencer gets the message of the request   
2. The influencer can either accept or deny the request  
3. If the request is accepted then the money is reserved for the Influencers selected charity.  
4. The user gets a notification of acceptance or rejection   
**Primary scenario:**  
    	1. User registers on Chafity.  
   	2. User searches for an influencer.  
	3. User sends a message request to his prefered influencer.  
	4. User pays with his credit card.  
	5. Influencer gets a message request.  
	6. Influencer accepts or rejects the message request.  
	7. The user gets a notification of acceptance or rejection   

### Donate to charities  
**ID:** UC2  
**Actor:** User  
**Precondition:**   
    	1-The user must have legitimate credit card information  
**Post conditions:**   
1. After the influencer has accepted the request then the money is transferred to the charity.  
**Primary scenario:**  
    	1. Influencer accepts message request.  
	2. The money is transferred to the charity’s bank account  

### Searching for Influencers  
**ID:** UC3  
**Actor:** User  
**Precondition:**   
    	1-The user must have been registered on the platform.  
**Post conditions:**   
1. The user gets a response for his search query  
**Primary scenario:**  
    	1. User searches for his preferred influenced  
	2. User gets a response back from Chafity displaying the response on his query.  

### Synchronizing with LinkedIn  
**ID:** UC4  
**Actor:** User  
**Precondition:**   
    	1-The user must have a LinkedIn account.  
**Post conditions:**   
1. An account is created for the user using his/her LinkedIn details.  
2. The user will be able to login with LinkedIn   
**Primary scenario:**  
    	1. User registers with LinkedIn.  
   	2. Chafity gets the user’s details through LinkedIn  
	3. Chafity creates an account for the user using his/her LinkedIn details.