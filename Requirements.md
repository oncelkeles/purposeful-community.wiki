# REQUIREMENTS
## 1. FUNCTIONAL REQUIREMENTS

<details>
<summary> <b>  1.1 USER REQUIREMENTS </b> </summary>

#### 1.1.1 Login & Sign up
* **1.1.1.1**  Users shall be able to sign up providing name, surname, e-mail address and password.
* **1.1.1.2** Only users with a boun.edu.tr will be able to sign up.
* **1.1.1.3** Users shall be able to login.
* **1.1.1.4** Users shall be able to reset password in case they forget. 
* **1.1.1.5** Users shall verify their e-mail upon signing up.
* **1.1.1.6** Passwords should match acceptance criteria.

#### 1.1.2 Profile
* **1.1.2.1** Each user shall have a profile page.
* **1.1.2.2** Users shall be able to customize their profile publicity.
* **1.1.2.3** Users shall be able to edit their profiles(name, department(faculty & department if student/professor, working department if other), job occupation if graduate, bio, age, interests, followed tags.)
* **1.1.2.4** Users shall see the number of comments written, posts published and tags followed on their own profile and others.
* **1.1.2.5** Users shall be able to see and click the posts they published. Upon click, the user is redirected to the post.  
* **1.1.2.6** Only email and name shall be mandatory.
* **1.1.2.7** Users shall be able to look at their own saved posts collection.

#### 1.1.3 Follow
* **1.1.3.1** Users shall be able to follow other users.
* **1.1.3.2** Users shall be able to follow tags.
* **1.1.3.3** Users shall be able to unfollow other users.
* **1.1.3.4** Users shall be able to unfollow tags.

#### 1.1.4 Feed
* **1.1.4.1** Users shall have a main feed.
* **1.1.4.2** Users’ main feed shall have posts according to the tags and users they are following.
* **1.1.4.3** Users shall be able to sort their feed according to publish time, top rated this week and top rated this month, top rated this year and top rated all time according to their follows. 

#### 1.1.5 Search
* **1.1.5.1** Users shall be able to search tags.
* **1.1.5.2** Users shall be able to search people.
* **1.1.5.3** Users shall be able to search posts.
* **1.1.5.4** Users shall be able to search events.
* **1.1.5.5** Users shall be able to filter posts by tags, type, date.
* **1.1.5.6** Users shall be able to filter events by status, tags and start date.
* **1.1.5.7** The search shall retrieve semantically similar results to the query according to the all information in people, tags and posts.

#### 1.1.6 Community
* **1.1.6.1** Users shall be able to create a new community.
* **1.1.6.2** Users that create a community shall be an organizer.
* **1.1.6.3** Members of a community shall be able to become an organizer upon acceptance by the organizers.

#### 1.1.7 Post Types
* **1.1.7.1** Users shall be able to create a new post type given that they are an organizer of a community.
* **1.1.7.2** Post types can be used by any member of the community when creating a new post.


#### 1.1.8 Posts
* **1.1.8.1** Users shall be able to create and share posts with any posts type of the regarding community.
* **1.1.8.2** Posts shall be shared under at least 2 tags, at most 5 tags.
* **1.1.8.3** Users shall be able to like posts.
* **1.1.8.4** The number of likes shall be visible to all users.
* **1.1.8.5** Users shall be able to save posts.
* **1.1.8.6** Users shall be able to delete a post they published.


#### 1.1.9 Events
* **1.1.9.1** Users shall have an Events section.
* **1.1.9.2** The events shall be listed chronologically according to their start dates by default.
* **1.1.9.3** Users shall be able to view the events as a list which shows the event’s title, time, description, quota and number of people attending it.
* **1.1.9.4** Users shall be able to create an event.
* **1.1.9.5** An event shall have a title, description, quota, start date, duration, channel(online or IRL), location(if IRL), ticket price(free or state if not), registration/purchase link.
* **1.1.9.6** Users shall be able to edit an event they posted.
* **1.1.9.7** Users shall be able to delete an event they posted.

#### 1.1.10. Comment
* **1.1.10.1** Users shall be able to comment below posts.
* **1.1.10.2** Users shall be able to comment below events.
* **1.1.10.3** Users shall be able to delete comments.

#### 1.1.11. Notification
* **1.1.11.1** Users shall receive notifications from posts they share.

