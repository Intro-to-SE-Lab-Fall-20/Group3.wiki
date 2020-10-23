## Register User
The user should be able to sign up to the email client to use the features available inside it.

**Priority: High**  
**Risk: Medium**  
**Story Points: 4**  
**Core Feature**  

**Sub stories:**  
* The password should have atleast 6 characters, 1 number, 1 uppercase letter, 1 lowercase letter, one special character.

**Task Breakdown:**
* Create textbox field to input username
* Create a field to input password
* Password characters should be masked
* Apply conditions for the user to be only able to give a strong password
* Give error message if password conditions are not met
* Create button to sign up.

**Acceptance Testing:**
* Click on Create Account
* Enter username
* Enter password and confirm password
* Click Submit to create account.
* Account is accessible only after creating an account

***

## User login
The user should be able to login with registered username and password to access their account.

**Priority: High**  
**Risk: Medium**  
**Story Points: 4**  
**Core Feature**  

**Task Breakdown:**
* Create textbox field to input username
* Create a field to input password
* Create button to login

**Acceptance Testing:**
* Click on Login.
* Enter username and password.
* If the user information does not match, show error.
* If the user details match, it takes us to the homepage.

***

## Write and send emails
The user should be able to compose, edit, and send emails to other users.

**Priority: High**  
**Risk: Medium**  
**Story Points: 4**  
**Core Feature**  

**Task Breakdown:**
* Create button to compose email from homepage
* Create textbox field to enter recipient email address
* Create textbox field to enter email Subject
* Create textbox field to enter email Body
* Create button for Send

**Acceptance Testing:**
* Click on Compose button
* Enter the sender's and recipient's email address
* Enter the message
* Click on Send
* An email is sent to the recipient

***

## Send Attachments
The user should be able to send attachments in an email.

**Priority: High**  
**Risk: Medium**  
**Story Points: 4**  
**Core Feature**  

**Task Breakdown:**
* Create a button to initiate sending an attachment
* Enable the user to search through their files and send attachment

**Acceptance Testing:**
* Click on compose email
* Enter Sender and recipient emails
* Enter subject and message
* Click on upload file to select a file from computer
* Click on send

***

## Search and Forward Emails
The user should be able to search through their emails and have a list of matching emails.

**Priority: High**  
**Risk: Medium**  
**Story Points: 4**  
**Core Feature**  

**Task Breakdown:**
* Create a textbox for the search query
* Send a query to the database to find matching emails
* Display the matching emails to the user as a list

**Acceptance Testing:**
* Click on Search email
* Enter a keyword to search and click submit
* Emails having keyword is displayed
* Select the email to forward
* Enter recipient email and click on Forward
* Forwarded email is sent to the recipient