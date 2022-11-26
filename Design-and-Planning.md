# FITogether
Design and Planning Document  
26/11/2022, version 1.2


## Document Revision History
* **Rev. 1.0** 2022-10-26 - initial version
* **Rev. 1.1** 2022-11-11 - E-R diagram and some APIs modified, implementation plan updated
* **Rev. 1.2** 2022-11-26 - E-R diagram and some APIs modified, implementation plan updated

## System Architecture
### Deployment
![system_architecture_1](https://user-images.githubusercontent.com/79067549/197315871-7cae3ebe-b1a7-4ad5-a112-655a3b4ff8f5.png)
Our services will be deployed through virtual environments using _docker_ on _AWS EC2_ servers. The user communicates with the _NGINX_ web server, and https communication will be applied in the process by using the free SSL/TLS certification provided by _let's encrypt_ and _certbot_. The web server will be connected to the frontend part and the backend part, respectively. Since the backend is Python-based, we will use the _uWSGI_ gateway to enable communication.

### Development
![system_architecture_2](https://user-images.githubusercontent.com/79067549/197315886-ee37ea9c-c2b1-400e-b649-65b65dc0de00.png)
The frontend is built through the _React_ library in the _Typescript_ language. _Redux_ will be used for state management, and _Jest_ and _reaction-testing-libratry_ will be used for testing. _ESLint_ and _Prettier_ will be used as lint tools for collaboration.  
The backend is built through the _Django_ framework in _Python_ language. As a database, _MySQL_, one of the representative RDBMSs, will be used. _Python unittest_ will be used for testing, and _Pylint_ will be used for Lint tool.  
We will use Google, Kakao, and Facebook OAuth APIs to provide social login services, and kakaomap APIs for map services. In addition, we will use _sonarcloud_ for static analysis of code, _Travis CI_ for continuous integrated testing, and _Coveralls_ to improve code reliability by increasing code coverage.


## Design Details
### Frontend View
<p align="center">
<br/><b>Main / User Profile</b><br/>
<img width="1370" alt="01_User" src="https://user-images.githubusercontent.com/10249736/197466357-50411e5b-85f1-4cdc-b5ac-31905d28d564.png">
<br/><br/><br/><b>Feature Overview</b><br/>
<img width="1408" alt="02_Overview" src="https://user-images.githubusercontent.com/10249736/197466371-eb7a9b4c-758f-4d81-aecc-fce4396dfb42.png">
<br/><br/><br/><b>Workout Log</b><br/>
<img width="1398" alt="03_WorkoutLog" src="https://user-images.githubusercontent.com/10249736/197466378-a035e118-ceec-418b-a883-b4e0541fd796.png">
<br/><br/><br/><b>Group</b><br/>
<img width="1314" alt="04_Group" src="https://user-images.githubusercontent.com/10249736/197466395-cdf0594c-a340-402a-8952-844e2cab612d.png">
<br/><br/><br/><b>Group Details</b><br/>
<img width="1385" alt="05_InGroup" src="https://user-images.githubusercontent.com/10249736/197466408-a9079fac-0b6f-4f3d-83ed-e5db29ec57c5.png">
<br/><br/><br/><b>Community - Posts</b><br/>
<img width="1254" alt="06_Community_posts" src="https://user-images.githubusercontent.com/10249736/197466420-a20441ec-caf5-42d3-ae33-a8879aa1cde2.png">
<br/><br/><br/><b>Community - Places</b><br/>
<img width="1158" alt="07_Community_places, info" src="https://user-images.githubusercontent.com/10249736/197466460-d2e6569a-df52-4dc7-b1a6-2876bf534f07.png">
<br/><br/><br/><b>Communication</b><br/>
<img width="600" alt="08_Communication" src="https://user-images.githubusercontent.com/10249736/197466480-5c9286f2-3997-47f9-976d-415b3c0e2b60.png">
</p>

### E-R Diagram
<p align="center">
<br/><b>Overview</b><br/>
<img alt="01_Overview" src="https://user-images.githubusercontent.com/10249736/204076328-2f5dffd5-9c51-413d-bab3-dbfafa4f1420.png">
<br/><br/><br/><b>User</b><br/>
<img alt="02_User" src="https://user-images.githubusercontent.com/79067549/203679149-f024faf2-a2f5-4b81-8afc-e3ddc762286c.PNG">
<br/><br/><br/><b>Group / Place</b><br/>
<img alt="03_Group/Place" src="https://user-images.githubusercontent.com/112922554/201295211-b70ffb81-54e3-4cdb-8f9d-416b7eee27ea.png">
<br/><br/><br/><b>Workout Log</b><br/>
<img width="966" alt="04_WorkouLog" src="https://user-images.githubusercontent.com/10249736/204076676-8bde3122-9e9a-490a-bcf0-5f28a8f1aec4.png">

<br/><br/><br/><b>Community(& Information, Tag)</b><br/>
<img width="1616" alt="05_Community" src="https://user-images.githubusercontent.com/10249736/204076240-1ae8f541-3463-4dd2-ad50-c19ca15cea45.png">

</p>

### Backend API
|Model|API|GET|POST|PUT|DELETE|
|---|---|---|---|---|---|
|**Image**|/api/image/|X|Upload image|X|X|
|**User**|/api/user/token/|Get csrf token|X|X|X|
||/api/user/login/|X|Log in|X|X|
||/api/user/signup/|X|Create account|X|X|
||/api/user/login/kakao/callback/|Kakao login callback function|X|X|X|
||/api/user/signup/social/validate/|X|X|Social login validate|X|
||/api/user/check/|Check token for automate login|X|X|X|
||/api/user/logout/|Log out|X|X|X|
||/api/user/profile/:user_id/|Get specified user|X|Edit specified user|Delete specified user|
||/api/user/profile/:user_id/content/|Get list of posts, comments, scraps of user|X|X|X|
|**Chatroom**|/api/chat/|Get chatroom list|Create chatroom|X|X|
||/api/chat/read/:room_id/|Update chatroom checked state|X|X|X|
||/api/chat/:room_id/|Get message list|X|X|X|
||/api/chat/group/:group_id/|Get group message list|X|X|X|
|**Post**|/api/post/|Get paginated post list or searched post list|Create post|X|X|
||/api/post/:post_id/|Get specified post|X|Edit specified post|Delete specified post|
||/api/post/:post_id/comment/|Get comments of specified post|X|X|X|
||/api/post/:post_id/func/|X|X|Execute given action(like, dislike, scrap, follow) on specified post|X|
|**Comment**|/api/comment/|X|Create comment|X|X|
||/api/comment/recent/|Get recent created comments|X|X|X|
||/api/comment/:comment_id/|X|X|Edit specified comment|Delete specified comment|
||/api/comment/:comment_id/func/|X|X|Execute given action(like, dislike) on specified comment|X|
|**Tag**|/api/tag/|Get tag list|Create tag|X|X|
||/api/tag/class/|X|Create tag class|X|X|
||/api/tag/search/|Get searched tag list|X|X|X|
|**Information**|/api/information/:information_name/|Get specified information|X|X|X|
|**Place**|/api/place/|Get place list|Create place|X|X|
||/api/place/:place_id/|Get specified place|X|Edit specified place|Delete specified place|
||/api/place/contents/|X|Upload image for a place|X|X|
||/api/place/:place_id/like/|X|Update a like state|X|X|
||/api/place/:place_id/dislike/|X|Update a dislike state|X|X|
||/api/place/:place_id/follow/|X|Update a follow state|X|X|
|**Review**|/api/review/|Get review list|Create review|X|X|
||/api/review/:review_id/|Get specified review|X|Edit specified review|Delete specified review|
||/api/review/:review_id/like/|X|Update a like state|X|X|
||/api/review/:review_id/dislike/|X|Update a dislike state|X|X|
|**Workout Log**|/api/fitelement/|X|Create fitelement|X|X|
||/api/fitelement/:fitelement_id/|Get a fitelement|X|Edit a fitelement|Delete fitelement|
||/api/fitelement/:year/:month/|Get fitelement list for a month|X|X|X|
|**Routine**|/api/fitelement/routine/|Get routine lists|Create routine|X|X|
||/api/fitelement/routine/:routine_id/|Get a routine|X|Edit routine name or update fitelement lists|Delete a routine|
|**Daily Log**|/api/fitelement/dailylog/:year/:month/:date/|Get a daily log|Post memo or add a fitelement|X|X|
|**Group**|/api/group/|Get group list|Create Group|X|X|
||/api/group/:group_id/|Get a group|X|X|Delete a group|
||/api/group/places/|Get place|X|X|X|
||/api/group/:group_id/cert/:month/|Get monthly cert list|X|X|X|
||/api/group/:group_id/cert/:date/|Get daily cert list|X|X|X|
||/api/group/:group_id/cert/:user/|X|Create user cert|X|X|
||/api/group/:group_id/member/|Get group’s members|Join group|X|Exit group|
||/api/group/:group_id/mem_check/|Get member's status|X|X|X|
||/api/group/:group_id/post/|Get group’s posts|Create group post|X|X|
||/api/group/:group_id/post/:post_id/|Get group’s post|X|Edit group’s post|Delete group’s post|
||/api/group/:group_id/chatroom/|Get group’s chatroom|Create message|X|X|
||/api/group/:group_id/chatroom/:message_id/|X|X|X|Delete message|



## Implementation Plan
|Page|Feature|Difficulty|Sprint|Lead Assignee|Prerequisite|Done|
|---|---|---|---|---|---|---|
|**Main**|login|2|3|Seungha Jeon||O|
||social login|3|3|Junyoung Kim||O|
|**Signup**|sign up|2|3|Seungha Jeon||O|
|**Mypage**|get profile|2|3|Seungha Jeon||O|
||edit profile|2|3|Seungha Jeon||O|
||upload image|3|3|Seungha Jeon||O|
||delete account|2|3|Seungha Jeon||O|
|**Chatting**|get chatroom list|3|3|Seungha Jeon||O|
||send message|4|3|Seungha Jeon||O|
||create chatroom|3|3|Seungha Jeon||O|
|**Notification**|get notification list|3|5|Seungha Jeon|All the other parts|X|
||check notification|3|5|Seungha Jeon|All the other parts|O|
||delete notification|3|5|Seungha Jeon|All the other parts|O|
|**Post**|get post|2|3|Junyoung Kim|User|O|
||create&edit post|2|3|Junyoung Kim|User|O|
||general features about post|4|3|Junyoung Kim|User|O|
||various contents|2|5|Junyoung Kim|Workout Log, Group, Place, Information|X|
||comment system|3|3|Junyoung Kim|User|O|
|**Tag**|basic tag system|2|3|Junyoung Kim||O|
||create tag class & tag|3|3|Junyoung Kim||O|
||filtering by tag|3|4|Junyoung Kim||O|
||delete tag|3|5|Junyoung Kim||X|
|**Information**|information system|3|4|Junyoung Kim||O|
|**Place**|get place|3|5|Junho Choi, Junyoung Kim|Tag system, Map API|X|
||create place|4|5|Junho Choi, Junyoung Kim|Tag system, Map API|X|
|**Information**|information system|4|5|Junyoung Kim||O|
|**Workout Log**|create&get fitelements|3|3|Jihyung Ko||O|
||edit fitelement|2|3|Jihyung Ko||X|
||delete fitelement|2|3|Jihyug Ko||O|
||show in monthly calendar|3|4|Jihyung Ko||O|
||calendar hover|2|4|Jihyung Ko||O|
||copy&paste fitelement|2|4|Jihyung Ko||O|
|**Routine**|routine|2|3|Jihyung Ko|Workout Log|O|
||delete routine|2|3|Jihyung Ko|Workout Log|X|
|**Daily Log**|image upload|2|4|Jihyung Ko||O|
||calorie graph|3|4|Jihyung Ko||O|
|**Group**|create&get groups|2|3|Junho Choi||O|
||delete group|2|3|Junho Choi||O|
||exit group|2|3|Junho Choi||O|
||get group members|2|3|Junho Choi||O|
||get member profile|2|4|Junho Choi|User|X|
||create challenge certification|3|4|Junho Choi||X|
||get challenges certification|3|4|Junho Choi||X|
||show certification in calender|3|4|Junho Choi||X|
||create group chat|4|4|Seungha Jeon|Group|O|
||create video chat|4|4|Junho Choi|Group|X|
||group place|2|5|Junho Choi|Group|O|
||create invitation|3|5|Junho Choi|Group|X|
||create group posts|2|5|Junho Choi|Group, Post|X|


## Testing Plan
For each sprint, we will conduct a unit/functional test for all functions implemented in the sprint. Once one integration function is completed, integration testing will be carried out on the sprint. We plan to use Coveralls for all testing so that code coverage is more than 80%.

### Unit Testing
For Unit Test, we will use _React-testing-library_, _Jest_, _Enzyme_ to test Frontend. We will use python default _unit test_ to test Backend.

### Functional Testing
For Functional Test, we will use _React-testing-library_, _Jest_, _Enzyme_, and python default _unit test_ mapped to API. We will use mock we have learned in lectures & practices.

### Integration Testing
For Integration Test, we will use _Travis CI_ and _Sonarcloud_ for code static analysis.