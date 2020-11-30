### Document Revision History

2020-10-31 [v1.0](https://github.com/swsnu/swpp2020-team8/wiki/Design-and-Planning/d25dbcd10758c8e98677976954ef4229e3388cc2) Initial version <br>
2020-11-13 [v1.1](https://github.com/swsnu/swpp2020-team8/wiki/Design-and-Planning/e8818a5c70571e6a22bc76ef5311119ecd56dcc1) Update ER Diagram & Axios Design <br>
2020-11-14 [v1.2](https://github.com/swsnu/swpp2020-team8/wiki/Design-and-Planning/62e7bd0419b0268cda134bdec11fe683045c36e8) Update Backend API & Axios Design <br>
2020-11-23 [v1.3](https://github.com/swsnu/swpp2020-team8/wiki/Design-and-Planning/cfeb5889ac4624a664225827ef8af404a97c72df) Update Backend API(ResponseRequest) <br>
2020-11-28 [v1.4](https://github.com/swsnu/swpp2020-team8/wiki/Design-and-Planning/e42074b87feeb63ff87883ba637651d4ba557f12) Update Backend API(Overall) <br>
2020-11-28 [v1.5](https://github.com/swsnu/swpp2020-team8/wiki/Design-and-Planning/b63724e207bddcdb531f6d5b71d9f0397b9b17bb) Update Feature-task difficulties & sprint <br>
2020-11-28 [v1.6](https://github.com/swsnu/swpp2020-team8/wiki/Design-and-Planning/2acb3078dbb46ea29098367da92fb52c2a038302) Update Backend API(FriendRequest, ResponseRequest, Notification, User)  
2020-11-30 [v1.7](https://github.com/swsnu/swpp2020-team8/wiki/Design-and-Planning/2acb3078dbb46ea29098367da92fb52c2a038302) Update Backend API(ResponseRequest, User, System Architecture, Testing Plan) <br>
2020-11-30 [v1.8](https://github.com/swsnu/swpp2020-team8/wiki/Design-and-Planning/e415066a9e5279c70d6fac0a63a9e02f1f654b43) Update System Architecture


## System Architecture

![System Architecture](https://user-images.githubusercontent.com/42240753/100621863-891ba000-3363-11eb-9a7f-b5240918ebf3.png)

- **Frontend**
  - React.js: frontend library
  - Redux: state management
- **Backend**
  - Django
  - Postgresql: database

## Backend

### Model ER-Diagram
[[Model ER-Diagram] Google Drive Link](https://drive.google.com/file/d/1qUJU9WcBaU-t35y7eP4IaLtngah_IR5I/view?usp=sharing)
![adoor - Backend Refactored ver](https://user-images.githubusercontent.com/37523788/99067263-bd663100-25ed-11eb-8f5e-7270baa53d35.jpeg)

### Backend API
| Model | API | GET | POST | PUT | DELETE |
|-|-|-|-|-|-|
| User | /api/user/ | Get user list | X | X | X |
|  | /api/user/:id/ | Get specified user | X | X | X |
|  | /api/user/token/ | Get token for user | X | X | X |
|  | /api/user/token/refresh/ | Refresh token for user | X | X | X |
|  | /api/user/token/verify/ | Verify token for user | X | X | X |
|  | /api/user/login/ | X | Sign user in | X | X |
|  | /api/user/signup/ | X | Create new user | X | X |
|  | /api/user/select-questions/ | Get sign up question list for user | X | X | X |
|  | /api/user/me/ | Get current user profile detail | Update current user info (including sign up questions) | X | X |
|  | /api/user/me/friends/ | Get friend list for user | X | X | X |
|  | /api/user/search/:query/ | Get result of username search | X | X | X |
|  | /api/user/friend/:friend_id/ | X | X | X | Delete friend for user |
| FriendRequest | /api/user/friend-requests/ | Get sent friend request list | Create new friend request from actor to recipient | X | X |
|  | /api/user/friend-requests/:recipient_id/ | X | X | X | Delete friend request from actor to recipient |
|  | /api/user/friend-requests/:recipient_id/respond/ | X | X | Accept or Reject friend request from actor to recipient | X |
|  | /api/user/friend-requests/:recipient_id/respond/ | X | X | Accept or Reject friend request from actor to recipient | X |
| Feed | /api/feed/all/ | Get all feed list | X | X | X |
|  | /api/feed/friend/ | Get friends feed  | X | X | X |
|  | /api/feed/anonymous/ | Get anonymous feed | X | X | X |
|  | /api/feed/user/:id/ | Get feed for specified user | X | X | X |
| Question | /api/feed/questions/ | Get question list | X | X | X |
|  | /api/feed/questions/daily/ | Get daily question list | X | X | X |
|  | /api/feed/questions/daily/recommended/ | Get daily recommended question list | X | X | X |
|  | /api/feed/questions/:id/ | Get specified question | X | X | X |
|  | /api/feed/questions/:id/friend/ | Get specified response in friend feed | X | X | X |
|  | /api/feed/questions/:id/anonymous/ | Get specified response in anonymous feed | X | X | X |
|  | /api/feed/questions/custom-questions/ | X | Create new custom question | X | X |
|  | /api/feed/questions/custom-questions/:id/ | Get specified custom question | X | Edit specified custom question | Delete specified custom question |
| ResponseRequest | /api/feed/questions/response-request/| X | Post (send) response request | X | X |
|  | /api/feed/questions/:question_id/response-request/:recipient_id | X | X | X | Delete specified response request |
|  | /api/feed/questions/:question_id/response-request/ | Get response request for specified question | X | X | X |
| Article | /api/feed/articles/ | X | Create new article | X | X |
|  | /api/feed/articles/:id/ | Get specified article | X | Edit specified article | Delete specified article |
| Response | /api/feed/responses/ | X | Create new response | X | X |
|  | /api/feed/responses/:id/ | Get specified response | X | Edit specified response | Delete specified response |
| Comment | /api/comments/ | X | Create new comment | X | X |
|  | /api/comments/:id/ | X | X | X | Delete specified comment |
| Like | /api/likes/ | X | Create new like | X | X |
|  | /api/likes/:id/ | X | X | X | Delete specified like |
| Notification | /api/notifications/ | Get notification list | X | Mark all notifications as read | X |
|  | /api/notifications/:id/ | X | X | Mark specified notification as read | X |

## Frontend
### UI Requirements(ver 0.1.0 updated from ver 0.0.2)
[[Wireframe] Google Drive Link](https://drive.google.com/file/d/1C0SAtAyG47qAsEOV1IL_4khyx1OwPBfG/view?usp=sharing)
<br/>
[[All Pages] Google Drive Link](https://drive.google.com/file/d/1gvpotiglRtFFp2NI3aUFTT6QaesZSErS/view?usp=sharing)
![adoor-ver-0 1 0](https://user-images.githubusercontent.com/37523788/99067824-affd7680-25ee-11eb-906f-1a860c60e5a6.jpg)

**Major update**
-  remove the function of sharing settings(friends/anonymous) for custom question
- add <QuestionBox/> with send button in response post
- replace <CustomQuestionWidget/> with custom question button
- change My Page and Friend Profile Page to User Page
- replace friend-related buttons with <FriendStatusButtons/>

**Minor update**
- add key color
- add like count for post author
- replace edit/delete button of post with more-dropdown
- add private-comment-button
- add share seetings(friends/anonymous) in Post Edit Page

### Frontend Components
#### **Pages**
[[Frontend Components - Pages] Google Drive Link](https://drive.google.com/file/d/14ulRR8DDaP4bvTqLkPmaw5g9r5ixDVbc/view?usp=sharing)
![adoor - Frontend Pages](https://user-images.githubusercontent.com/37523788/97774048-0e126e80-1b98-11eb-9d0b-0860a913e1de.jpeg)

#### **Components**
[[Frontend Components - Components] Google Drive Link](https://drive.google.com/file/d/1HOIPKNc8WV0bREho-af_pasSQGDriU1Z/view?usp=sharing)
![adoor - Frontend Components](https://user-images.githubusercontent.com/37523788/97774047-0ce14180-1b98-11eb-8da1-ee87cebb6153.jpeg)

### Frontend Description

All pages excluding *[Authorization Related]* pages described below include Question List Widget, Friend List Widget and Header which includes a logo of adoor, user search bar, the user’s profile icon, notification icon and logout button by default. (`<QuestionListWidget/>`, `<FriendListWidget/>`, `<Header/>`).

#### **Page**
*[Authorization Related]*<br/><br/>
**1. Login Page (/login)**<br/>
- Let a user login with his/her own account.
- If the user clicks the ‘Sign up’ button, redirect to the Sign Up Page.

**2. Sign Up Page (/signup)**<br/>
- Let a user create a new account.
- If the user clicks the ‘Sign up’ button, redirect to the Question Selection Page.

**3. Question Selection Page (/select-questions)**
- Show 10 questions selected by _adoor_.
- Let users choose 5 questions that he/she would like to answer.
- If the user clicks the 'Done’ button, create a new account and redirect to the Friend Feed Page.

*[Post Related]*<br/><br/>
**4. Friend Feed Page (/friends)**<br/>
- Show all posts written by the authorized user and his/her friends. (`<PostList/>`)
- Let users create a new post by setting an audience for his/her post. (`<NewPost/>`)
- If the user clicks a certain post, redirect to the Post Detail Page.
- If the user clicks the ‘Submit’ button, add the new post to the feed([Friend/Anonymous]) according to the audience he/she set right before.<br/>
- Components included: `<PostList/>`, `<NewPost/>`

**5. Anonymous Feed Page (/anonymous)**<br/>
- Show all posts written by the authorized users that are shared anonymously. (`<PostList/>`)
- Let users create a new post by setting an audience for his/her post. (`<NewPost/>`)
- If the user clicks a post, redirect to the Post Detail Page.
- If the user clicks the ‘Submit’ button, add the new post to the feed([Friend/Anonymous]) according to the audience he/she set right before.<br/>
- Components included: `<PostList/>`, `<NewPost/>`

**6. Post Detail Page (/post/:id)**<br/>
- Show a detailed page of a post including comments and replies. (`<ResponseItem/>`, `<ArticleItem/>`, `<QuestionItem/>`)
- Let users create a new comment or a new reply for the post.
- If the user clicks the 'Edit’ button for his/her own post, redirect to the Post Edit Page.
- If the user clicks the 'Delete’ button for his/her own post, delete the post.<br/>
- Components included: `<ResponseItem/>`, `<ArticleItem/>`, `<QuestionItem/>`

**7. Post Edit Page (/post/:id/edit)**<br/>
- Let users edit his/her own post. (`<PostEdit/>`)
- If the user clicks the ‘Submit’ button, update the post.<br/>
- Components included: `<PostEdit/>`

*[Question Related]*<br/><br/>
**8. Question Feed Page (/questions)**<br/>
- Show all posted questions. (`<QuestionList/>`)
- If the user clicks the ‘Send’ button, open the Question Send Modal. (`<QuestionSendModal/>`)
- If the user clicks a question, redirect to the Question Detail Page.<br/>
- Components included: `<QuestionList/>`, `<QuestionSendModal/>`

**9. Question Detail Page (/questions/:id)**<br/>
- Show a detailed page of a question. (`<QuestionItem/>`)
- Show all  responses to the question. (`<ResponseList/>`)<br/>
- Components included: `<QuestionItem/>`, `<ResponseList/>`
 

*[User Management Related]*<br/><br/>
**10. User Page (/users/:id)**<br/>
- Show all posts the user wrote. (`<PostList/>`)
- Let users select the tab([All/Article/Response/Question]). (`<PostTabs/>`)<br/>
- Components included: `<PostList/>`, `<PostTabs/>`

**11. User Search Result Page (/users/search?q=’’)**<br/>
- Show all users the user searched for. (`<FriendItem/>`)
- If the user clicks one of the users’ profile icon or name, redirect to the User Page of the selected user.<br/>
- Components included: `<FriendItem/>`

**12.  Friends Page (/users/:id/friends)**<br/>
- Show all friends of the user. (`<FriendItem/>`)
- Let users manage his/her own friends.
- If the user clicks one of his/her friend’s name or profile icon, redirect to the User Page of the selected friend.<br/>
- Components included: `<FriendItem/>`

**13.  Notification Page (/notifications)**<br/>
- Show all notifications the user received. (`<NotificationItem/>`)
- Let users select the tab([All/Friend Request/Received Questions]). (`<NotificationTabs/>`)
- If the user selects [Friends Request] tab, show all friends who sent requests.  (`<FriendItem/>`)
- Let users accept or decline the friends request(s).
- If the user selects [Received Questions] tab, show all questions he/she received.<br/>
- Components included: `<NotificationItem/>`, `<NotificationTabs/>`, `<FriendItem/>`

#### **Widget**
**1. Question List Widget**<br/>
- Show 5 random daily questions recommended by adoor.
- If the user clicks the ‘Refresh’ button, regenerate questions randomly.
- If the user clicks the 'Fold/Unfold’ button, fold/unfold the widget.
- If the user clicks a question, redirect to the Question Detail Page.

**2. Friend List Widget**<br/>
- Show all friends of the user. (`<FriendItem/>`)
- If the user clicks the friend’s username or profile icon, redirect to the User Page of the selected friend.
- If the user clicks the ‘Manage’ button, redirect to the Friends Page.
 
#### **Modal**
**1. Custom Question Modal**<br/>
- Let users create a question by setting an audience for his/her post. (`<NewPost/>`)
- If the user clicks the ‘Submit’ button, redirect to the feed ([Friend/Anonymous])  where the question is posted.
- If the user clicks the 'Close’ button, close the modal.

**2. Question Send Modal**<br/>
- Let users send a question to his/her friend(s).
- Let users choose friends to whom to send. (`<FriendItem/>`)
- If the user clicks the ‘Send’ button, send the question to selected friends.
- If the user clicks the 'Close’ button, close the modal.

### Frontend Components Relationship
[[Frontend Components Relationship] Google Drive Link](https://drive.google.com/file/d/1XTp9vk960qC1CXcUQVmZIshlaz8e97TE/view?usp=sharing)
![adoor - Frontend Relations](https://user-images.githubusercontent.com/37523788/97774046-0ce14180-1b98-11eb-864d-593e6662d38b.jpeg)

### States of Reducer
| Reducer       | State                     | Description                                            |
| ------------- | ------------------------- | ------------------------------------------------------ |
| User          | user                      | contains user information                        |
| Questions     | sampleQuestions           | array of sample questions to pick @ sign up page       |
|               | randomQuestions           | random questions (updated when refresh button clicked) |
|               | recommendedQuestions      | recommended questions for user                         |
|               | selectedQuestion          | question object @ question detail page                 |
|               | selectedQuestionResponses | response objects of selected question                  |
|               | dailyQuestions            | daily questions displayed @ question feed              |
| Posts         | anonymousPosts            | array of anonymous post objects                         |
|               | friendPosts               | array of friends' post objects                          |
|               | selectedUserPosts               | array of posts of currently visited user                             |
|               | selectedPost             | post object at post detail page                        |
| Friends       | friendList                | array of friend objects with profile                   |
|               | selectedUser           | profile objects of currently visited user page        |
|               | searchUserResults         | results of user search with username                   |
| Notifications | receivedNotifications     | array of all received notifications                    |



### Actions of Reducer

| Reducer       | Action                                           | Function                                                                                              |
|---------------|--------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| User          | login({ email, password })                                          | send email/password, and receive current user profile                               |
|               | logout()                                         | logout current user                                                                                   |
|               | signUp({ email, username, password, questions })                                         | send user info(email, username, password, favorite questions), check validation, and login            |
| Questions     | getRecommendedQuestions(userId)                        | get recommended questions for current user                                                          |
|               | getDailyQuestions()                                | get all daily questions for Question feed                                                         |
|               | getRandomQuestions()                             | get random questions when refresh button on Question List Widget is clicked                                     |
|               | createCustomQuestion(questionObj)                                 | create a custom question                                                                                     |
|               | createResponseRequests(receiverId, questionId)                                   | send response request to selected friends on selected question                                                                  |
|               | getSelectedQuestion(questionId)                            | get selected question for Question Detail Page                                                      |
|               | getResponsesByQuestion(type, questionId)         | get responses by selected questions with type[friend/anonymous], questionId                           |
|               | getSampleQuestions()                             | get sample questions at signup                                                                      |
| Posts         | CreateResponse(postObj)                                 | create a response
|               | CreateArticle(postObj)                                  | create a article
|               | getPostsByType(type[anon/friends/user], userId) | get posts(responses, articles, questions) with type[friend/anonymous/user] (and userId for user type) |
|               | resetPosts()                                     | reset all posts state when page changes                                                               |
|               | editMyPost(postId, newPostObj)            | edit selected post                                                                                    |
|               | deleteMyPost(postId)                                   | delete selected post                                                                                  |
|               | getSelectedPost(postId)                                | get selected post for Post Detail Page                                                                |                                                                             |
|               | toggleLike(type, id)                           | toggle like for selected post/comment/reply                                                                         |
|               | createComment(commentObj, postId)                               | create a comment for selected post                                                                       |
|               | deleteComment(commentId)                         | delete selected post                                                                                  |                                                                    |
|               | createReply(commentObj, commentId)                                       | create a reply for selected comment                                                                      |
|               | deleteReply(commentId)                                    | delete selected reply                                                                                 |                                                                     |
| Friends       | getMyFriendList()                                   | get all friends(userId, username)                                                                     |
|               | addFriend(friendId)                                      | add friend to friend list when accept friend request
|               | deleteFriend(friendId)                                   | delete friend from friend list when delete friend request
|               | searchUserByUsername(query)                           | get username search result                                                                            
|               | sendFriendRequest(userId)                        | send friend request when click Friend Request Button                                                  |
 Notifications | getNotifications()                               | get all notifications                                                                                 |
|               | readNotification(notificationId)                              | read selected notification                                                                           |
|               | readAllNotifications()                          | read all notifications                                                                               |
|               | deleteNotification(notificationId)                             | delete selected notification when delete + accept friend request                                               |


### Axios Design
[[Axios Design] Google Drive Link](https://drive.google.com/file/d/1zpKaSuPtZgA0D--9BrSWGZcZByiw9cj3/view?usp=sharing)
![adoor - axios (1)](https://user-images.githubusercontent.com/37523788/99140740-d0c5da80-2687-11eb-91bd-c61260ecb70e.jpeg)

## Implementation Plan
### Project Development Dependencies
[[Project Development Dependencies] Google Drive Link](https://drive.google.com/file/d/1DG9T3zQGdWMlmQEe5Xg1xO6kMSBV4mIP/view?usp=sharing)
<br>
![adoor - Dependencies](https://user-images.githubusercontent.com/37523788/97774132-d526c980-1b98-11eb-8862-3407552c17e3.jpeg)

### Feature-task difficulties & sprint
| Page              | Feature                            | Tasks                                                                     | Priority | Time(days) | Sprint | Assignees |  etc |
|-------------------|------------------------------------|---------------------------------------------------------------------------|----------|------------|--------|-----------|----------|
| Authentication    | Sign Up                            | Write User Information                                                    | Medium   | 1          | 2      | 규리        |          |
|                   |                                    | Provide Sample Questions Data                                             | Medium   | 1          | 2      | 규리        |          |
|                   |                                    | Show Sample Questions                                                     | Medium   | 1          | 2      | 규리        |          |
|                   |                                    | Pick Questions                                                            | Medium   | 1          | 2      | 규리        |          |
|                   | Login                              | User Log In                                                               | Medium   | 1          | 2      | 지나        |          |
|                   | Logout                             | User Log Out                                                              | Medium   | 1          | 2      | 지나        |          |
| Common            |                                    | Pagination (Inifinite Scroll)                                             | Medium   | 2          | 4      |   규리        |          |
|                   |                                    | Post / Comment timestamp                                                  | Medium   | 1          | 4      |    규리       |          |
|                   | Header                             | Implement App Header                                                      | Medium   | 1          | 2      | 진선        |          |
|                   | QuestionListWidget                 | Import Questions                                                          | High     | ?          | 2-4    |    재원       |          |
|                   |                                    | Implement QuestionListWidget                                              | Medium   | 1          | 2      | 진선        |          |
|                   |                                    | Schedule Questions                                                        | High     | ?          | 2-4    |     재원      |          |
|                   |                                    | Implement Question Recommendation Algorithm                               | High     | ?          | 3-5    |   재원        |          |
|                   |                                    | View Recommended Questions                                                | High     | ?          | 2-5    |  재원         |          |
|                   |                                    | Refresh & Get Random Questions                                            | Medium   | 2          | 2-3    |   진선        |          |
|                   |                                    | Fold / Unfold Widget                                                      | Medium   | 1          | 2      |    진선       |          |
|                   |                                    | Create New Question                                                       | Medium   | 2          | 4      |   진선        |          |
|                   |                                    | Go To Question Detail Page When Clicking On Question                      | Medium   | 1          | 3-4    |  진선         |          |
|                   | FriendListWidget                   | View Friends List                                                         | High     | 2          | 2-3    |   규리        |          |
|                   |                                    | Implement FriendListWidget                                                | Medium   | 1          | 2      | 진선        |          |
|                   |                                    | Visit Friend's Page By Clicking On Profile                                | Medium   | 1          | 5      |  지나         |          |
| Main Page         | [Friend, Anonymous, Question] Feed | Browse Answers By Friends                                                 | High     | 2          | 3-4    | 규리       |          |
|                   |                                    | Browse Answers By Anonymous                                               | Medium   | 2          | 3-4    | 지나       |          |
|                   |                                    | View Question Feed                                                        | Medium   | 2          | 3-4    | 진선       |          |
|                   |                                    | Send Questions                                                            | Medium   | 2          | 4      |  진선         |          |
|                   |                                    | Write Answers to Selected Question                                        | High     | 2          | 3-4    | 진선,규리     |          |
|                   | Create Post                        | Write Article                                                             | High     | 1          | 3      | 지나,규리      |          |
|                   |                                    | Set Visibility of New Post                                                | Medium   | 1          | 3      | 지나      |          |
| User Feed         | User Posts                         | View Posts of Page Owner                                                  | High     | 2          | 4      | 지나          |          |
|                   |                                    | View Profile of Page Owner                                                | High     | 2          | 4      |  지나         |          |
| Post Detail       |                                    | View Question And Answer                                                  | High     | 1          | 4      |  진선         |          |
|                   |                                    | View Comments                                                             | Medium   | 1          | 4      | 규리      |          |
|                   |                                    | Like Post                                                                 | Medium   | 1          | 4      | 지나       |          |
|                   |                                    | Write Comment                                                             | Medium   | 1          | 4      |  규리         |          |
|                   |                                    | Write Comment Reply                                                       | Low      | 2          | 4      |  규리         |          |
|                   |                                    | Visit Author's Page By Clicking Icon                                      | Medium   | 1          | 4      |  규리         |          |
|                   |                                    | Edit Post                                                                 | Medium   | 1          | 3-4    | 지나       |          |
|                   |                                    | Delete Post                                                               | Medium   | 1          | 3      |  진선         |          |
| Question Detail   |                                    | View Current Question                                                     | High     | 1          | 3-4    |  진선         |          |
|                   |                                    | View Answers of Current Question                                          | High     | 1          | 3-4    |   진선        |          |
|                   |                                    | Show Friend Modal When Send Button Clicked                                | Medium   | 1          | 4      |   지나        |          |
|                   |                                    | Send Current Question To Selected Friend                                  | Medium   | 2          | 4      |  진선         |          |
|                   |                                    | Show Input Area When Write Button Clicked                                 | Medium   | 1          | 3      |  진선         |          |
|                   |                                    | Post Answer to Current Question                                           | Medium   | 1          | 3      |     진선      |          |
| My Page           | Profile                            | View Profile Info                                                         | Low      | 1          | 5      |   지나        |          |
|                   | Friends                            | Manage Friends                                                            | Low      | 2          | 5      |  규리         |          |
|                   |                                    | Search Friend By Username                                                 | Medium   | 1          | 5      |   재원        |          |
|                   |                                    | Add Friend                                                                | High     | 1          | 4-5    |   재원        |          |
| Notification      |                                    | View Friends Request                                                      | High     | 1          | 5      |   재원        |          |
|                   |                                    | View Response Request                                                     | Medium   | 2          | 5      |  재원      |          |
|                   |                                    | Reactions To My Posts                                                     | Medium   | 1          | 4      |  규리         |          |
|                   |                                    | Answers To Questions that I requested to friend                           | Low      | 2          | 5      | 규리      |          |
|                   |                                    | Click Friend Request => Go To Noti Page (Friend Request Tab Selected)     | Low      | 1          | 5      |  진선         |          |
|                   |                                    | Click Question Request => Go To Noti Page (Question Request Tab Selected) | Low      | 1          | 5      |   진선        |          |
|                   |                                    | Click Reaction To My Post => Go To Post Detail Page                       | Low      | 1          | 5      |   지나        |          |
|                   |                                    | Click Answers To Questions I Requested => Go To Post Detail Page          | Low      | 1          | 5      |   지나        |          |
| Notification Page |                                    | View All Notifications                                                    | High     | 2          | 3-5    |   진선        |          |
|                   |                                    | View All Friends Request                                                  | Medium   | 1          | 3-5    |   진선        |          |
|                   |                                    | Respond to Friend Request                                                 | Medium   | 1          | 3-5    |     진선      |          |
|                   |                                    | View All Received Questions                                               | Medium   | 1          | 3-5    |     진선      |          |

## Testing Plan
In each sprint, every components and modules will be tested, with code coverage over 80%. The following frameworks will be used for testing:
- React: Enzyme, Jest. 
- Django: Python unit test

Also, in sprint 4, we will start to use Integration testing to test that desired changes occur in the UI when events are fired. All required properties of a particular component should properly pass to the descendant component. These are the frameworks to be utilized: 
- React & Redux : Enzyme, Jest.  
- Django : Python test, Django-test-plus

We will also leverage E2E testing(functional testing) and load testing tools to verify system-wide behaviors, from client-side to server-side. This will be done in the final sprint using the following frameworks: 
- Django : Locust

