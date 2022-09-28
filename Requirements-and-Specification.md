# FITogether
Requirements and Specification Document  
mm/dd/yyyy, version Major.minor


## Document Revision History
* Rev. 1.0 yyyy-mm-dd - initial version


## Project Abstract
... (~200 words)


## Customer
...


## Competitive Landscape
...


## User Stories

### #1 - Log in (Sprint ?)

**Story**
> _**As a**_ FITogether user,  
> _**I want to**_ log in with my account,  
> _**So that**_ I can do various actions that require account information, such as looking at my profile or writing a post.

**Actor**
* A regular user

**Precondition**
* The user should have already signed up and created his own account.
* The user must not be in the login state.

**Scenario**
1. The actor clicks the login button at the top of the web, or enters a page that is accessible only login users can access.
2. The actor enters his username and password and clicks the login button.
3. Upon successful login, the user is redirected to the main page.

**Exceptions**
* The username and password entered are incorrect or blank
  * Alert the appropriate warning message.

**Acceptance Test**
* Users who succeed in logging in should be redirected to the main page and be able to view their profile information instead of the login button at the top of the web.
* If the user fails to log in, the user must stay on the login page without redirect, and a message corresponding to the cause of the failure must be alerted.


### #2 - Sign up (Sprint ?)

**Story**
> _**As a**_ user who want to use FITogether for the first time,  
> _**I want to**_ create my own account,  
> _**So that**_ I can log in with my account and use various functions of FITogether.

**Actor**
* User without an account

**Precondition**
* The user must not be in the login state.

**Scenario**
1. The actor clicks the login button at the top of the web, or enters a page that is accessible only login users can access.
2. The actor clicks the create new account button at the bottom of the login page.
3. The actor enters the information needed to create an account. Items required are username, nickname, password, password confirm, height, weight, and gender.
4. If the sign up is successful, the user becomes a login state and is redirected to the main page.

**Exceptions**
* Duplicate user name or nickname, or incorrect field exists.
  * Alert the appropriate warning message.

**Acceptance Test**
* Users who succeed in signing up should be redirected to the main page and be able to view their profiles at the top of the web while logged in to the account.
* If the user fails to sign up, the user must stay on the signup page without redirect, and a message corresponding to the cause of the failure must be alerted.
  * If a user with the same username or nickname already exists, alert the message that it is duplicated.
  * If the password and password confirm do not match, the mismatch message is alerted.
  * Alert a warning message if an empty or unselected field exists.
  * If body information data such as height or weight is abnormally input, an invalid message is alerted.


## User Interface Requirements
...