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
1. The actor is on the main page, or tries to enter a page that only login users can access. In the latter case, the page is redirected to the login page.
2. The actor enters the username and password, and clicks login button.
3. Upon successful login, page is redirected to the main page. Unlike before login, the main page displays various elements such as posts and group recruitment.

**Exceptions**
* The username and password entered are blank
* The account corresponding to username and password does not exist

**Acceptance Test**
* **WHEN** the user clicks social login button (Google, Kakao, Facebook)
* **THEN** the user state becomes a login state and page is redirected to the main page
* **GIVEN** that the user enters a valid username and password
* **WHEN** the user clicks login button
* **THEN** the user state becomes a login state and page is redirected to the main page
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
1. The actor is on the main page or the login page.
2. The actor clicks 'create new account' text at the bottom of the page.
3. The page is redirected to the signup page.
4. The actor enters information needed to create an account. Inputs required are username, nickname, password, and simple physical information such as height and weight.
5. The actor clicks signup button.
6. If the sign up is successful, the actor becomes a login state and page is redirected to the main page.

**Exceptions**
* Duplicate username/nickname, or invalid input exists.

**Acceptance Test**
* **GIVEN** that the user enters valid inputs
* **WHEN** the user clicks signup button
* **THEN** the user's account is created on the server based on the input value
* **THEN** the user state becomes a login state and page is redirected to the main page
* **GIVEN** that the user enters one or more invalid input
* **WHEN** the user clicks signup button
* **THEN** the user stays on the page without redirecting, and error message is alerted. The message appears appropriate for each situation, such as duplicate values with already existing accounts, incorrect password verification, empty or unselected values, or abnormal body information figures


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
1. Regardless of which page the actor is on, the actor clicks logout button.
2. A confirmation message appears stating, "Are you sure you want to log out?"
3. The actor clicks confirm button.
4. The actor becomes a logout state and page is redirected to the main page.

**Exceptions**
* None

**Acceptance Test**
* **GIVEN** that the user is working on tasks that require account information, such as modifying profiles
* **WHEN** the user clicks logout button
* **THEN** the user state becomes a logout state
* **THEN** the page is redirected to the main page without any errors or alerts.


### #4 - Check profile (Sprint ?)

**Story**
> _**As a**_ regular user,  
> _**I want to**_ check the profile of myself or other users,  
> _**So that**_ I can see basic information or a list of posts written, and send messages to others.

**Actor**
* A regular user

**Precondition**
* The user must be in the login state.

**Scenario**
1. The actor enters his/her profile page. 
2. The actor checks related information such as profile picture, nickname, and list of writing.
3. The actor clicks 'edit profile' button, changes nickname and profile picture, and then clicks confirm button.
4. The information appears with changes.
5. The actor enters another person's profile page.
6. The actor clicks 'send message' button on the profile page and sends a message related to the exercise question.
7. The actor looks up the post about the exercise routine in the list of posts written on the profile page.

**Exceptions**
* Access the profile page of a non-existent user
* Attempt to change profile to invalid input value

**Acceptance Test**
* **GIVEN** that the user is logged in
* **WHEN** the user enters his/her profile page
* **THEN** the user can check all related information by changing the tab and edit the profile.
* **WHEN** the user enters another user's profile page
* **THEN** the user can only see public information, such as nicknames or written posts, and can start chatting with the 'send message' button
* **WHEN** the user enters the profile page of a user who does not exist
* **THEN** The user receives a "non-existent user" alert, and the page is redirected to the main page.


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
1. The actor clicks 'sign out' button on his/her profile page.
2. A pop-up window appears to check the password, and the actor enters the password correctly.
3. The page is redirected to the sign out page.
4. After reading the instructions, the actor finally clicks the confirm button.
5. The FITogether server deletes data about the actor.
6. The actor becomes a logout state and page is redirected to the main page.

**Exceptions**
* The password is wrong

**Acceptance Test**
* **GIVEN** that the user clicks sign out button and looks at the pop-up window
* **WHEN** the user enters the wrong password
* **THEN** A warning message alerts for the wrong input, the pop-up window disappears, and the user sees the profile page
* **GIVEN** that the user has written a number of posts and comments and belongs to groups and chat rooms
* **WHEN** the user finally clicks the sign out button
* **THEN** posts and comments written by the user are deleted, processed as leaving the group or chat room to which the user belongs, and if the user was the group leader, it is delegated to any user
* **THEN** the page is redirected to the main page, and the user becomes a logout state


### #6 - Chatting (Sprint ?)

**Story**
> _**As a**_ regular user,  
> _**I want to**_ chat with other users,  
> _**So that**_ I can share useful information about exercise.

**Actor**
* A regular user X, Y

**Precondition**
* X and Y are both FITogether users.

**Scenario**
1. Actor X is on actor Y's profile page.
2. Actor X clicks 'send message' button.
3. The page is redirected to the chat page.
4. Actor X sends a question message about exercise to actor Y.
5. Actor Y receives a notification about the message.
6. Actor Y checks the message on the chat page and replies to it.
7. Actor X checks reply message and continues the conversation.

**Exceptions**
* ???
* ???

**Acceptance Test**
* **GIVEN** ???
* **WHEN** ???
* **THEN** ???


### #7 - Notification (Sprint ?)

**Story**
> _**As a**_ ???,  
> _**I want to**_ ???,  
> _**So that**_ ???.

**Actor**
* ???

**Precondition**
* ???
* ???

**Scenario**
1. ???
2. ???
3. ???

**Exceptions**
* ???

**Acceptance Test**
* **GIVEN** ???
* **WHEN** ???
* **THEN** ???


## User Interface Requirements
...