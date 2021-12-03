# Team Meetings
<details>
  <summary> September 29, 2021 </summary>
<br>

* _Location & Time: Google Meet, 3:00PM - 4:00PM MST_
* _Attendance: Belton, Katherine, King, Manu_

### Summary:
* First meeting: introductions, discuss familiarity with web framework, discuss project deliverables
* Identified that Models for Author and Posts will allow members to move forward with working on other user stories
* Agreed upon Models for Author and Posts as the current primary task (to be completed Oct. 1)

### Action items:
* Send out meeting invite for next meeting (Friday, Oct. 1)
* Read over project specifications for Author and Posts before next meeting
* Create Django project and push to dev branch on GitHub before next meeting

</details>

<details>
  <summary> October 1, 2021 </summary>
<br>

* _Location & Time: Google Meet, 3:00PM - 4:00PM MST_
* _Attendance: Belton, Katherine, King, Manu, Poulomi_

### Summary:
* Discussed restructuring project folders such that communication betweens apps is more consistent with Django's recommended workflow
* Looked at Author model thus far
* Agreed upon Post model implementation as the subject for next week's meeting (Oct. 4)

### Action items:
* Finalize project structure, push changes to Github
* Create project board
* Finalize Author model, push to Github
* Start looking into implementing Post model (to be addressed during Monday's meeting)

</details>

<details>
  <summary> October 4, 2021 </summary>
<br>

* _Location & Time: Google Meet, 4:00PM - 5:00PM MST_
* _Attendance: Belton, Katherine, King, Manu, Poulomi_

### Summary:
* Looked at current state of Author model
* Identified areas in Project spec that require further clarification
* Decided on individual tasks to work on, will be addressed in next meeting (Oct. 8)

### Action items:
* Ask TAs to clarify the following:
  * id and url fields in Author model - do these need to be identical? Alternatively, can id just contain the uuid, url will contain complete path?
  *  US 2.07 - how are we to accomplish this? Connect to a Github API to access user's github activity?
* Manu & Poulomi - working on frontend for Author
* King & Belton - working on Posts model
* Katherine - working on Author model

</details>

<details>
  <summary> October 8, 2021 </summary>
<br>

* _Location & Time: Google Meet, 2:00PM - 3:00PM MST_
* _Attendance: Belton, Katherine, King, Manu, Poulomi_

### Summary:
* Review login/register/logout functionality
  * functionality is present, users can successfully register/login/logout
* Review Post model
  * model is complete, with the exception of _content_ field
  * Posts save to db from admin, do not currently save to db from webpage
* Review Inbox model
  * in progress
* Review Author model
  * model is complete, with the exception of json wrapper for authors/ api

### Action items:
* Manu - working on Inbox model
* Poulomi - cleaning up frontend for register/login/logout, tests for login
* King & Belton - working on Post model
* Katherine - working on tests for Author model
* _Everyone: Check-in on Sunday (Oct. 11)_

</details>

<details>
  <summary> October 13, 2021 </summary>
<br>

* _Location & Time: Google Meet, 2:00PM - 3:00PM MST_
* _Attendance: Belton, Katherine, King, Manu, Poulomi_

### Summary:
* Discuss progress since last meeting

### Action items:
* Push temporary working models of Post/Inbox to dev
* Reconvene once dev has the latest working models
* Decide on which user stories we would like to have done before P1 deadline

</details>

<details>
  <summary> October 22, 2021 </summary>
<br>

* _Location & Time: Google Meet, 2:00PM - 3:00PM MST_
* _Attendance: Belton, Katherine, King, Manu, Poulomi_

### Summary:
* Discuss progress since last meeting

### Action items:
* Katherine: working on Followers/FriendRequest
* Manu: working on frontend for My Stream
* King: finalizing Post backend
* Belton: working on Comments
* Poulomi: working on frontend for My Stream

</details>

<details>
  <summary> October 25, 2021 </summary>
<br>

* _Location & Time: Google Meet, 2:00PM - 2:15PM MST_
* _Attendance: Belton, Katherine, King, Manu, Poulomi_ (other commitment, to be updated post meeting)

### Summary:
* Discuss progress since last meeting
* Followers seems to require ManyToMany model, Manu is familiar with this so he will try it out
* Post and Comments will be merged together shortly once Belton and King are ready
* Dicussed soft deadline of Wednesday to push a working state of the project to main branch in preparation for Friday's due date
* Katherine will clarify with TAs during this week's lab about next week's (Nov. 3rd) P1 Demo process

### Action items:
* Katherine: working on integrating GitHub activity into My Stream
* Manu: working on frontend for My Stream, Followers/FriendRequest
* King: finalizing Post backend, integrating with Comments
* Belton: finalizing Comments backend, integrating with Post
* Poulomi: working on Followers/FriendRequest

</details>

<details>
  <summary> October 27, 2021 </summary>
<br>

* _Location & Time: Google Meet, 2:00PM - 3:00PM MST_
* _Attendance: Belton, Katherine, King, Manu, Poulomi_

### Summary:
* Discuss progress since last meeting
* Merge working branches into dev
* Merge dev into main
* Compiled Inbox/Stream and demo related questions to ask TAs during lab 
* Reviewed completed User Stories with current state of project

### Action items:
* Katherine: fixing Author tests, writing API documentation
* Manu: Inbox frontend, bug fixes related to part 1
* King: Merge add_post view to view and add edit/delete function of post
* Belton: Fix Posts and Comments foreign key issue
* Poulomi:

</details>

<details>
  <summary> November 10, 2021 </summary>
<br>

* _Location & Time: Google Meet, 2:00PM - 2:20PM MST_
* _Attendance: Belton, King, Manu, Poulomi_

### Summary:
* Discuss progress since last meeting
* Keep Progress board up to date

### Action items:
* Katherine: fixing Author tests, writing API documentation
* Manu: Working on inbox follower
* King: Working on editing and deleting function on manage posts
* Belton: Fix Posts and Comments foreign key issue and continue on comments
* Poulomi: Working on front-end bugs and Followers back-end

</details>

<details>
  <summary> November 22, 2021 </summary>
<br>

* _Location & Time: Google Meet, 2:00PM - 3:00PM MST_
* _Attendance: Belton, King, Manu, Poulomi, Katherine_

### Summary:
* Discuss progress since last meeting
* Update User stories progress

### Action items:
* Contact T25 for node connection
* Contact 2nd team for node connection
* Figure out deploying website to Heroku
* Have contact established with other teams by Wednesday
* Merge latest functionality into dev before Wednesday evening Demo

</details>

<details>
  <summary> November 26, 2021 </summary>
<br>

* _Location & Time: Google Meet, 2:00PM - 3:00PM MST_
* _Attendance: Belton, King, Manu, Poulomi, Katherine_

### Summary:
* Discuss progress since last meeting
* Update User stories progress
* Delete Posts is done, Edit is partially done

### Action items:
* Katherine: author edit profile page, tie up other loose ends before demo, API documentation, Postman tests
* Manu: working on bug fixes for Inbox, frontend view for Posts, Comments, also AJAX
* King: working on Posts backend
* Belton: working on comments, collaborating with Manu for comments frontend
* Poulomi: building out frontend for sending requests
* Brandon: pagination for Inbox, frontend pagination for Inbox, testing
* Everyone: pull from deploy branch when creating new branches

</details>

<details>
  <summary> December 3, 2021 </summary>
<br>

* _Location & Time: Google Meet, 2:00PM - 3:00PM MST_
* _Attendance: Belton, King, Poulomi, Katherine_

### Summary:
* Discuss progress since last meeting


### Action items:
* Email Zoe about demo video deadline
* Grab screenshot of a foreign post once Frontend is complete (currently WIP)
* Add button to profile to redirect to their stream
* Add button to profile to Unfriend an Author
* Get clarification on the definition of 'Unfriend'

### Individual Action items:
* Katherine: sending Private or Friends Posts to Inbox and My Stream
* Manu: followers API endpoint
* King: sending foreign comments
* Belton: frontend view for foreign Posts
* Poulomi: sending friend requests to remote authors, unfriending remote/local authors
* Brandon: frontend Testing
* Everyone: pull from deploy branch when creating new branches

</details>

# TA Meetings