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
* The user should have already signed up and created his/her own account.
* The user should not be in the login state.

**Scenario**
1. The actor clicks on the login text at the top of the web or enters a page that is accessible only to the login user.
2. The page is redirected to the login page.
3. The actor enters the username and password, and clicks the login button.
4. Upon successful login, page is redirected to the main page.

**Exceptions**
* The username and password entered are blank
* The account corresponding to username and password does not exist

**Acceptance Test**
* **GIVEN** that the user enters a valid username and password
* **WHEN** the user clicks login button
* **THEN** the page is redirected to the main page and be able to view profile information instead of the login text at the top of the web
* **GIVEN** that the user entered a blank or incorrect username and password
* **WHEN** the user clicks login button
* **THEN** the user stays on the page without redirecting, and error message for blank or incorrect input is alerted


### #2 - Sign up (Sprint ?)

**Story**
> _**As a**_ user who is new to FITogether,  
> _**I want to**_ create my own account,  
> _**So that**_ I can log in with my account and use various functions of FITogether.

**Actor**
* User without an account

**Precondition**
* The user must not be in the login state.

**Scenario**
1. The actor clicks on the login text at the top of the web or enters a page that is accessible only to the login user.
2. The page is redirected to the login page.
3. The actor clicks the 'create new account' text at the bottom of the login page.
4. The page is redirected to the signup page.
5. The actor enters the information needed to create an account. Inputs required are username, nickname, password, password confirm, height, weight, and gender.
6. The actor clicks the signup button.
7. If the sign up is successful, the actor becomes a login state and page is redirected to the main page.

**Exceptions**
* Duplicate username/nickname, or invalid field exists.

**Acceptance Test**
* **GIVEN** that the user enters valid inputs
* **WHEN** the user clicks signup button
* **THEN** the user's account is created on the server based on the input value
* **THEN** the page is redirected to the main page and be able to view profile information instead of the login text at the top of the web
* **GIVEN** that the user enters one or more invalid input
* **WHEN** the user clicks signup button
* **THEN** the user stays on the page without redirecting, and error message is alerted. The message appears appropriate for each situation, such as duplicate values with already existing accounts, incorrect password verification, empty or unselected values, or abnormal body information figures.


### #3 - Log out (Sprint ?)

**Story**
> _**As a**_ regular user,  
> _**I want to**_ log out,  
> _**So that**_ I can get out of the login state after using the service.

**Actor**
* A regular user

**Precondition**
* The user must be in the login state.

**Scenario**
1. Regardless of which page the actor is on, the actor clicks the logout button in a pop-up window that appears when actor clicks on the profile at the top of the web.
2. A confirmation message appears stating, "Are you sure you want to log out?"
3. The actor clicks the confirm button.
4. The actor becomes a logout state and page is redirected to the main page.

**Exceptions**
* None

**Acceptance Test**
* **GIVEN** that the user is working on tasks that require account information, such as modifying profiles
* **WHEN** the user clicks logout button
* **THEN** the user state becomes a logout state.
* **THEN** the page is redirected to the main page without any errors or alerts.


### #4 - Check profile (Sprint ?)

**Story**
> _**As a**_ regular user,  
> _**I want to**_ check the profile of myself or other users,  
> _**So that**_ I can see basic information or a list of posts written, and send messages to others.

**Actor**
* A regular user

**Precondition**
* None

**Scenario**
1. The actor enters his/her profile page. 
2. The actor checks related information such as profile picture, nickname, and list of writing.
3. The actor clicks the 'edit profile' button, changes nickname and profile picture, and then clicks the confirm button.
4. The information appears with changes.
5. The actor enters another person's profile page.
6. The actor clicks the 'send message' button on the profile page and sends a message related to the exercise question.
7. The actor looks up the post about the exercise routine in the list of posts written on the profile page.

**Exceptions**
* Access the profile page of a non-existent user
* Attempt to change profile to invalid input value

**Acceptance Test**
* **GIVEN** that the user is not logged in
* **WHEN** the user enters another user's profile page
* **THEN** the user can only see published information such as nicknames and written posts
* **THEN** the user cannot use profile editing or message sending functions
* **GIVEN** that the user is logged in
* **WHEN** the user enters his/her profile page
* **THEN** the user can check all related information by changing the tab at the top and edit the profile. The 'send message' button is not visible
* **WHEN** the user enters another user's profile page
* **THEN** the user can only see published information, such as nicknames or written articles, and can start chatting with the 'send message' button
* **GIVEN** that the user regardless of login status
* **WHEN** the user enters the profile page of a user who does not exist
* **THEN** The user receives a "non-existent user" message, and the page is redirected to the main page.


### #5 - Sign out (Sprint ?)

**Story**
> _**As a**_ regular user,  
> _**I want to**_ delete my FITogether account,  
> _**So that**_ I can erase my account and the data related to my account from the FITogether server.

**Actor**
* A regular user

**Precondition**
* The user must be in the login state.

**Scenario**
1. The actor clicks on the 'sign out' text on his/her profile page.
2. A pop-up window appears to check the password, and the actor enters the password correctly.
3. The page is redirected to the sign out page.
4. After reading the instructions, the actor finally clicks the confirm button.
5. The FITogether server deletes data about the actor.
6. The actor becomes a logout state and page is redirected to the main page.

**Exceptions**
* The password is wrong

**Acceptance Test**
* **GIVEN** that the user clicks on the sign out text and looks at the pop-up window
* **WHEN** the user enters the wrong password
* **THEN** A warning message alerts for the wrong input, the pop-up window disappears, and the user sees the profile page
* **GIVEN** that the user has written a number of posts and comments and belongs to groups and chat rooms
* **WHEN** the user finally clicks the sign out button
* **THEN** posts and comments written by the user are deleted, processed as leaving the group or chat room to which the user belongs, and if the user was the group leader, it is delegated to any user
* **THEN** the page is redirected to the main page, and the user becomes a logout state


## User Interface Requirements
...