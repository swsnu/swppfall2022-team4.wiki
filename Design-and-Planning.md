# FITogether
Design and Planning Document  
??/??/2022, version major.minor


## Document Revision History
* **Rev. 1.0** 2022-??-?? - initial version


## System Architecture
### Deployment
![system_architecture_1](https://user-images.githubusercontent.com/79067549/197315871-7cae3ebe-b1a7-4ad5-a112-655a3b4ff8f5.png)
Our services will be deployed through virtual environments using **docker** on **AWS EC2** servers. The user communicates with the **NGINX** web server, and https communication will be applied in the process by using the free SSL/TLS certification provided by **let's encrypt** and **certbot**. The web server will be connected to the frontend part and the backend part, respectively. Since the backend is Python-based, we will use the **uWSGI** gateway to enable communication.

### Development
![system_architecture_2](https://user-images.githubusercontent.com/79067549/197315886-ee37ea9c-c2b1-400e-b649-65b65dc0de00.png)
The frontend is built through the **React** library in the **Typescript** language. **Redux** will be used for state management, and **Jest** and **reaction-testing-libratry** will be used for testing. **ESLint** and **Prettier** will be used as lint tools for collaboration.  
The backend is built through the **Django** framework in **Python** language. As a database, **MySQL**, one of the representative RDBMSs, will be used. **Python unittest** will be used for testing, and **Pylint** will be used for Lint tool.  
We will use Google, Kakao, and Facebook APIs to provide social login services, and kakaomap APIs for map services. In addition, we will use **sonarcloud** for static analysis of code, **Travis CI** for continuous integrated testing, and **Coveralls** to improve code reliability by increasing code coverage.


## Design Details
### Frontend View


### E-R Diagram


### Backend API
|Model|API|GET|POST|PUT|DELETE|
|---|---|---|---|---|---|
|**User**|/api/user/login/|X|Log in|X|X|
||/api/user/social_login/|X|Social Log in|X|X|
||/api/user/signup/|X|Create account|X|X|
||/api/user/check/|Check token for automate login|X|X|X|
||/api/user/logout/|Log out|X|X|X|
||/api/user/:user_id/|Get information of a particular user|X|Edit information of a particular user|Delete account|
|**Post**|/api/posts/|Get post list|Create post|X|X|
||/api/posts/:post_id/|Get specified post|X|Edit specified post|Delete specified post|
||/api/posts/contents/|X|Upload image for post content|X|X|
||/api/posts/:post_id/like/|X|Update a like state|X|X|
||/api/posts/:post_id/dislike/|X|Update a dislike state|X|X|
||/api/posts/:post_id/scrap/|X|Update a scrap state|X|X|
||/api/posts/:post_id/follow/|X|Update a follow state|X|X|
|**Comment**|/api/comments/|Get comment list|Create comment|X|X|
||/api/comments/:comment_id/|Get specified comment|X|Edit specified comment|Delete specified comment|
||/api/comments/:comment_id/like/|X|Update a like state|X|X|
||/api/comments/:comment_id/dislike/|X|Update a dislike state|X|X|
|**Place**|/api/places/|Get place list|Create place|X|X|
||/api/places/:place_id/|Get specified place|X|Edit specified place|Delete specified place|
||/api/places/contents/|X|Upload image for a place|X|X|
||/api/places/:place_id/like/|X|Update a like state|X|X|
||/api/places/:place_id/dislike/|X|Update a dislike state|X|X|
||/api/places/:place_id/follow/|X|Update a follow state|X|X|
|**Review**|/api/reviews/|Get review list|Create review|X|X|
||/api/reviews/:review_id|Get specified review|X|Edit specified review|Delete specified review|
||/api/reviews/:review_id/like/|X|Update a like state|X|X|
||/api/reviews/:review_id/dislike|X|Update a dislike state|X|X|

## Implementation Plan
|Page|Feature|Difficulty|Sprint|Assignee|
|---|---|---|---|---|
|**Main**|login|2|2|Seungha Jeon|
||social login|3|3|Seungha Jeon|
|**Signup**|sign up|2|2|Seungha Jeon|
|**Mypage**|get profile|2|3|Seungha Jeon|
||edit profile|2|3|Seungha Jeon|
||delete account|2|3|Seungha Jeon|
|**Chatting**|get chatroom list|3|4|Seungha Jeon|
||send message|4|4|Seungha Jeon|
||exit chatroom|3|4|Seungha Jeon|
|**Notification**|get notification list|3|5|Seungha Jeon|
||check notification|3|5|Seungha Jeon|
||delete notification|3|5|Seungha Jeon|


## Testing Plan
### Unit Testing
### Functional Testing
### Integration Testing

