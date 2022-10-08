# FITogether
Requirements and Specification Document  
mm/dd/yyyy, version Major.minor


## Document Revision History
* Rev. 1.0 yyyy-mm-dd - initial version


## Project Abstract
FITogether is a web service that helps individuals exercise in various ways. Users can create or participate in a group challenge. In the group challenge, they can perform and certify certain exercises with the members over a period of time. Users can record individual exercise logs on the web service, and when they register physical information and exercise records, they will see visualized exercise logs. Users can share exercise logs, exercise routines, questions, and information, and access exercise-related news, videos, and more from the web service. All posts are automatically tagged by AI and can retrieve classified information. Users can chat freely with each other and video call if necessary.


## Customer
FITogether's target is anyone interested in fitness and health. As more and more people enjoy exercising day by day, we want to provide various services that can help and motivate them. We expect FITogether to be particularly helpful to the following people.
- Those who have just started exercising and don't know how to start
- Those who want to systematically manage their exercise logs and compare them to others
- Those who want to encourage each other and move forward with common goals
- Those who want information ranging from exercise routines to exercise place reviews or helpful fitness tips


## Competitive Landscape
As interest about health and fitness increased so far, there were many fitness-related web services or applications which include '_Planfit_', '_SoundGym_', '_Fleek_', '_BodyCalendar_', '_DaGym_', '_MonsterZym_', '_Challengers_', etc. These services provide some information for exercise types and fitness centers, recommend routine based on user's information, or include community systems. However, those features are distributed over the different services, heavily focused on only the mobile devices, and provide somewhat different information depending on the service the user uses. The following figure and table summarize the features of those services. As those services are selected based on their special features or the number of users, the figure can be regarded as a brief summary of related business.
![image](https://user-images.githubusercontent.com/79067549/194710644-d2a814ff-0b5d-4286-a60a-e6ac71c29066.png)
![image](https://user-images.githubusercontent.com/79067549/194710646-891d4651-b4ea-4e3a-844d-c6a2086d34c3.png)  
Distributed information about fitness might confuse beginners since there is no exclusive service where they can get the most useful information. Moreover, strong motivation is required to persist their challenge, and especially, this is the case for fitness. For these reasons, FITogether will provide strong motivation through **the group system and the challenge system**. Also, we will provide **well-organized information** for each exercise type and build **a versatile community** through which lots of information can be shared.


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
* Send an empty message
* Access chat room with user who has signed out

**Acceptance Test**
* **GIVEN** that user X is on user Y's profile page
* **WHEN** user X clicks 'send message' button and sends a message to user Y
* **THEN** user Y can see that a message has arrived from a notification icon or a notification page
* **THEN** user Y can see that a chat room with user X has newly appeared in the chat room list
* **THEN** user Y can send a message and continue the conversation as user X did
* **GIVEN** that the user is in one of the chat rooms
* **WHEN** the user doesn't enter anything in the message input
* **THEN** the send message button is disabled and appears in a non-clickable


### #7 - Notification (Sprint ?)

**Story**
> _**As a**_ regular user,  
> _**I want to**_ know if there's a new notification,  
> _**So that**_ I can interact with other users and check their responses.

**Actor**
* A regular user

**Precondition**
* The user must be in the login state.

**Scenario**
1. The actor logs in.
2. The actor sees that a new notification has arrived from notification icon at the top of the web.
3. The actor clicks notification icon and then clicks 'more notifications' to go to notification page.
4. The actor finds out that there are several new comments posted on actor's recent post.
5. The actor clicks on the notification to go to post page, reads the comments, and leaves a reply.

**Exceptions**
* Notifications related to deleted content

**Acceptance Test**
* **GIVEN** that the user is on notification page and is viewing various types of notifications
* **WHEN** the user clicks on one of the notifications
* **THEN** clicked notification is deleted from the notification list
* **THEN** the page is redirected to a page of content related to the notification
* **GIVEN** that the user has not yet checked the notification, and the content indicated by the notification has already been deleted
* **WHEN** the user clicks on one of the notifications
* **THEN** An alarm message is alerted that the corresponding content has been deleted, and the page is redirected back to the notification page


## User Interface Requirements
...