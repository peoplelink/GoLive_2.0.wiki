## **SignIn**
![](https://github.com/peoplelink/GoLive_2.0/blob/images/golive_images/5.1-Login/5.1-Login.001.jpeg)
![](https://github.com/peoplelink/GoLive_2.0/blob/images/golive_images/5.1-Login/5.1-Login.002.jpeg)
![](https://github.com/peoplelink/GoLive_2.0/blob/images/golive_images/5.1-Login/5.1-Login.003.jpeg)

**About:** A SignIn is a set credential used to authenticate a user. Most often, these consist of a username and password. SignIns are used by mobile apps and the Web. They are a security measure design to prevent unauthorized access to confidential data.

After processing of signup...
**SignIn:** For SignIn user must have needed a user id and respective password. If the user enters any wrong credentials, the App will throw an error. 

**Parameters:**

     **Required         Name           Type            Description **
     Yes                Email ID       String          The identifier the user uses to Sign in to his/her account.
     Yes                Password       String          The password the user uses to Sign in to his/her account.
                                                       Empty passwords are invalid and are not excepted.

When signing in with the user name and password, you will either sign indirectly or be asked to pass some challenges before getting authenticated.

The user object returned from Auth. sign will contain challenge name and challenge para if the user needs to pass those challenges. You can call corresponding functions based on those two parameters

**Using API:**
The /SignIn endpoint signs the user in. It loads the SignIn page and presents the authentication options configured for the client to the user. 


**Adding a Mobile App to Amazon Cognito User Pool**
         
     
 



