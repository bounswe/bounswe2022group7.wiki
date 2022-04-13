# Table of Contents
* [Glossary](#glossary)
* [1\. Functional Requirements](#1-functional-requirements)
  * [1.1. User Requirements](#11-user-requirements)
    * [1.1.1. Sign Up](#111-sign-up)
    * [1.1.2. Sign In](#112-sign-in)
    * [1.1.3. Guest Users](#113-guest-users)
    * [1.1.4. Discussion Forum](#114-discussion-forum)
    * [1.1.5. Events](#115-events)
    * [1.1.6. Copyright](#116-copyright)
    * [1.1.7. Account Verification](#117-account-verification)
    * [1.1.8. Bidding](#118-bidding)
    * [1.1.9. Home Page](#119-home-page)
    * [1.1.10. Profile Page](#1110-profile-page)
    * [1.1.11. Reporting and Blocking](#1111-reporting-and-blocking)
    * [1.1.12. Communications](#1112-communications)
    * [1.1.13. Annotations](#1113-annotations)
    * [1.1.14. Search and Filter](#1114-search-and-filter)

  * [1.2. System Requirements](#12-system-requirements)
    * [1.2.1. Registered User/Artist Data](#121-registered-userartist-data)
    * [1.2.2. Discussion Forum](#122-discussion-forum)
    * [1.2.3. Events](#123-events)
    * [1.2.4. Copyright](#124-copyright)
    * [1.2.5. Account Verification](#125-account-verification)
    * [1.2.6. Bidding](#126-bidding)
    * [1.2.7. Recommendation System](#127-recommendation)
    * [1.2.8. Artistic Value Calculation](#128-artistic-value-calculation)
    * [1.2.9. Annotations](#129-annotations)
    * [1.2.10. Search and Filter](#1210-search-and-filter)

* [2\. Non-Functional Requirements](#2-non-functional-requirements)
  * [2.1 Annotations](#21-annotations)
  * [2.2 Accessibility](#22-accessibility)
  * [2.3 Performance and Reliability](#23-performance-and-reliability)
  * [2.4 Security](#24-security)
  * [2.5 Legal and Ethical Issues](#25-legal-and-ethical-issues)

# Glossary
* **Artistic Values**: Determined based on an internal point system calculated using the user's various activities.
* **Guest User**: A user with restricted abilities who have not signed in to the platform.
* **Home Page**: The main page of the platform which welcomes the users. 
* **Interaction Level**: A number every user has, that is measured by the number of comments/shares the user has on the platform.
* **Physical Exhibitions**: Art exhibitions created by users with sufficient artistic value points that take place in a physical location. 
* **Online Galleries**: A collection of pieces of art created by users with sufficient artistic value points that take place on the online platform.
* **Popularity Level**: A number every user has that is measured by the number of followers, copyrighted items, and art exhibitions user has on the platform.
* **Registered User/Artist**: Users or artists who have signed in with an email address and password to the platform.
* **User Level**: A number every user has that is calculated by using the user's interaction and popularity levels.
* **Verified Account**: A user account verified on the user's demand according to the calculated artistic values.
* **Post**: An entry created by a registered user on the discussion forum.
* **Reply**: A comment written by a registered user under posts on the discussion forum.
* **Comment**: A comment written by a registered user in the comments sections of exhibitions, online galleries, collections, or pieces of art.



# 1. Functional Requirements

## 1.1 User Requirements

### 1.1.1. Sign Up
* 1.1.1.1: Guest users shall be able to register for an account by providing an email address and a password.
* 1.1.1.2: Duplicate email addresses shall not be accepted.
* 1.1.1.3: Guest users who are trying to sign up shall also pick a unique username to complete the registration process.
* 1.1.1.4: Duplicate usernames shall not be accepted.
* 1.1.1.5: Guest users could provide extra information while signing up, like name, surname, location, age.
* 1.1.1.6: Guest users shall choose their account type, "Artist" or a "Regular User".
* 1.1.1.7: Users shall be able to change their email address and password, anytime.
* 1.1.1.8: Users shall be able to delete their accounts without any requisites, anytime.

### 1.1.2. Sign In
* 1.1.2.1: Users shall be able to sign in using their email and password combination, or username and password combination.
* 1.1.2.2: Users shall be able to sign out without a restriction.
* 1.1.2.3: Users shall be able to use "Remember Me" option when signing in. This way, they will automatically be signed in when they access the platform.

### 1.1.3. Guest Users
* 1.1.3.1: Guest Users shall be able to view profile pages, art items, pages of online/physical exhibitions.
* 1.1.3.2: Guest Users shall be able to use the search/filter functionality.
* 1.1.3.3: Guest Users shall not be able to make any changes in the state of the system.

### 1.1.4 Discussion Forum

* 1.1.4.1: Registered users and artists shall be able to publicly discuss art on the discussion forum.
* 1.1.4.2: Registered users and artists shall be able to create posts in the discussion forum.
   * 1.1.4.2.1: Registered users and artists shall be able to edit their posts in the discussion forum.
   * 1.1.4.2.2: Registered users and artists shall be able to remove their posts in the discussion forum.
* 1.1.4.3: Registered users and artists shall be able to reply to posts in the discussion forum.
   * 1.1.4.3.1: Registered users and artists shall be able to edit their replies under discussion posts.
   * 1.1.4.3.2: Registered users and artists shall be able to remove their replies under discussion posts.
   * 1.1.4.3.3: Discussions shall include an upvoting system where registered users can upvote or downvote replies.

### 1.1.5 Events

* 1.1.5.1: Artists shall be able to arrange events by themselves or collaboratively.
* 1.1.5.2: Artists shall be able to edit events. [1.2.3.5]
  * 1.1.5.2.1: Artists shall be able to add collaborators to events.
  * 1.1.5.2.2: Artists shall be able to remove collaborators from events.
  * 1.1.5.2.3: Artists shall be able to edit event information (title, description, time, etc.).  
  * 1.1.5.2.4: Artists shall be able to edit event location in Physical Exhibitions.
  * 1.1.5.2.5: Artists shall be able to edit external platform links in Online Galleries.
* 1.1.5.3: Artists shall be able to remove events they created. [1.2.3.6]
* 1.1.5.4: Artists shall be able to arrange **Online Galleries** using the platform.
   * 1.1.5.4.1: Artists shall be able to add art items to Online Galleries.
   * 1.1.5.4.2: Artists shall be able to remove art items from Online Galleries.
   * 1.1.5.4.3: Artists shall be able to indicate and link an outside platform for their Online Galleries if they choose to host it in another platform.
* 1.1.5.5: Artists shall be able to arrange **Physical Exhibitions** using the platform.
   * 1.1.5.5.1: Artists shall be able to mark event location in Physical Exhibitions. [1.2.3.2]
   * 1.1.5.5.2: Artists shall be able to notify their followers about Physical Exhibitions.
   * 1.1.5.5.3: Users shall be able to view physical exhibitions on a map showing their location. [1.2.3.2]
   * 1.1.5.5.4: Users shall be able to mark their geographic locations via the platform using geotagging when they are attending a Physical Exhibition. [1.2.3.3]
* 1.1.5.6: Users shall be able to indicate that their participation in the event. [1.2.3.7]
* 1.1.5.7: Users shall be able to cancel their participation to a event. [1.2.3.7]

### 1.1.6 Copyright

* 1.1.6.1: Artists shall be able to demand copyright protection for their art items [1.2.4.1]
* 1.1.6.2: Users and artists shall be able to report infringements of copyright

### 1.1.7 Account Verification

* 1.1.7.1: Users shall be able to apply to be verified. [1.2.5.1]

### 1.1.8 Bidding

* 1.1.8.1: Artists shall be able to sell their copyrighted art items with a bidding system.
* 1.1.8.2: Users and artists shall be able to bid for art items on the bidding system.
   * 1.1.8.2.1: An artist shall be able to determine a minimum limit that buyer can't bid below.
   * 1.1.8.2.2: Bidders shall not be able to bid below the last offer but can increase it.
* 1.1.8.3: If an artist accepts an offer given, s/he can put a deadline for the owner of the winning offer to complete the payment so that fake bids, bid rigging, etc. can be prevented.
* 1.1.8.4: Artists shall not be able to end the bidding by withdrawing the item and not selling it at all.

### 1.1.9 Home Page

* 1.1.9.1: The home page shall highlight the most popular artworks and events of the previous week as well as the events in the coming days that are highly anticipated by the users for the guests.
* 1.1.9.2: The home page shall be customized for registered users with upcoming events and artworks of the followed artists. 
* 1.1.9.3: Guest users shall be able to see popular artworks and events in the home page.

### 1.1.10 Profile Page

* 1.1.10.1 Followers and the users that a certain user follows shall be visible in his/her profile page.
* 1.1.10.2 The physical exhibitions/online galleries that a user is attending shall be visible in his/her profile page.
* 1.1.10.3 The profile page shall include name, surname, location, username and profile picture.
* 1.1.10.4 The profile page shall include the art items that the user has made a bid for.
* 1.1.10.5 The profile page shall include the verification status of the user.
* 1.1.10.6 The users shall be able to edit the information included in their profile pages.
* 1.1.10.7 Art items that an artist have shall be visible in his/her profile page.

### 1.1.11 Reporting and Blocking

* 1.1.11.1 Users shall be able to block any other user as they would like.
* 1.1.11.2 Users shall be able to unblock the users that they have previously blocked as they would like.
* 1.1.11.3 Users shall be able to report an art work, an artist, a regular user, a forum post, a comment, or an online or physical exhibition.
    * 1.1.11.3.1 Users shall be able to report the art works, forum posts, comments, or online or physical exhibitions that are inappropriate (e.g. including violence, explicit images, etc.) or the users being involved in such activities.
    * 1.1.11.3.2 Users shall also be able to report the events (e.g. online galleries, or physical exhibitions) if they are inappropriate.
    * 1.1.11.3.3 Users shall be able to report the art works and the artists for copyright infringement by filling the details about the original art work.
    * 1.1.11.3.4 Malicious reports might cause the reporting user to get punished.

### 1.1.12 Communications
* 1.1.12.1: All users shall be able to view existing comments made by other users.
* 1.1.12.2: Registered users and artists shall be able to comment on existing entries, which include exhibitions, online galleries, collections or pieces of art.
* 1.1.12.3: Registered users and artists shall be able to upvote and downvote comments of other users.
* 1.1.12.4: Registered users and artists shall be able to follow other users.
* 1.1.12.5: Registered users and artists shall be notified about activities done by followed users.
* 1.1.12.6: Registered users and artists shall be able to remove their comments.
* 1.1.12.7: Registered users and artists shall be able to edit their comments.

### 1.1.13 Annotations
* 1.1.13.1: Registered users shall be able to annotate text segments with corresponding links.
    * 1.1.13.1.1: Registered users shall be able to annotate text segments in discussion posts.
    * 1.1.13.1.2: Registered users shall be able to annotate text segments in comment sections.
    * 1.1.13.1.3: Artists shall be able to annotate text segments in their own exhibition descriptions and online gallery descriptions.
    * 1.1.13.1.4: Artists shall be able to annotate text segments in their own art item descriptions.
* 1.1.13.2: Registered users shall be able to annotate various content by adding custom labels.
    * 1.1.13.2.1: Registered users shall be able to label discussion posts.
    * 1.1.13.2.2: Artists shall be able to label their own exhibition and online galleries.
    * 1.1.13.2.3: Artists shall be able to label their own art items.
* 1.1.13.3: Registered users shall be able to bookmark discussion posts, art items, exhibitions and online galleries.

### 1.1.14 Search and Filter
* 1.1.14.1: Guest and registered users shall be able to use the search bar to semantically search for exhibitions, art items, users, posts on the discussion forum
* 1.1.14.2: Guest and registered users shall be able to filter the search results based on artist, location, date.

## 1.2 System Requirements

### 1.2.1 Registered User/Artist Data

* 1.2.1.1: System shall keep track of the artists followed by the user or artist.
* 1.2.1.2: System shall track certain activities and calculate **interaction level**. 
    * 1.2.1.2.1: Comments under exhibitions, online galleries, collections or pieces of art shall be tracked.
    * 1.2.1.2.2: Posts about exhibitions, online galleries, collections or pieces of art shall be tracked.
* 1.2.1.3: System shall keep track of *number of followers, number of copyrighted items and number of art exhibitions*. Using these data, system shall calculate a **popularity level**.
* 1.2.1.4: System shall calculate a user **level** for each user using the interaction and popularity levels. The level shall be invisible to everybody but the user itself.
* 1.2.1.5: System shall keep track of users' activities.
* 1.2.1.6: System shall enable or disable a user's certain activities according to the user's level.
* 1.2.1.7: System shall keep track of the geotagging information of the user whenever a user attends a physical event and activates their geotagging. [1.1.5.3]

### 1.2.2 Discussion Forum

* 1.2.2.1: System shall include a text editor for creating entries on the discussion and replying to discussions. 
* 1.2.2.2: System shall display entries in the discussion forum based on the upvotes received, making the most upvoted ones appear at the top.[1.1.4.2]

### 1.2.3 Events


* 1.2.3.1: System shall include a map that visually shows locations of physical events. [1.1.5.5.1]
* 1.2.3.2: System shall keep track of the geotagging information of the physically held events. This information will be used to infer which physical events the user has attended. [1.1.5.5.4]
* 1.2.3.3: System shall allow only the users with sufficient artistic value points to create any kind of event. (Online galleries, Physical exhibitions)
* 1.2.3.4: System shall only allow the users who created the event to edit it. [1.1.5.2]
* 1.2.3.5: System shall only allow the users who created the event to remove it. [1.1.5.3]
* 1.2.3.6: System shall keep track of participating users. [1.1.5.7] [1.1.5.8]

### 1.2.4 Copyright

* 1.2.4.1: System shall be able to issue copyright protection for the art items [1.1.6.1] 
* 1.2.4.2: System shall be able to provide the users with a way to send their reports about copyright infringements.
* 1.2.4.3: After considerations, system shall take an action on the valid reports by penalizing the violator.
    * 1.2.4.3.1: System shall immediately remove the post that is deemed to be violating the copyrights of the original artist.
    * 1.2.4.3.2: System might take the actions on its sole decision including but not limited to restricting the violator's account from posting for a duration, dropping his/her verification status or his/her account's level, or even completely deleting his/her account.



### 1.2.5 Account Verification

* 1.2.5.1: When a user or an artist applies to be verified, system shall be able to verify their account based on calculated artistic values. (See the glossary for the definition of artistic values and the factors that affect the calculations.) [1.1.7.1]

### 1.2.6 Bidding
* 1.2.6.1: System shall provide a deadline mechanism for the completion of the asset exchange between the artist and the user who made the winning offer.
    * 1.2.6.1.1: After the auction, system shall make artist and client agree on the deadline of the transfer.
    * 1.2.6.1.2: System shall punish the bidder if s/he does not complete the payment until the deadline.
* 1.2.6.1.2: After the completion of the exchange, the artist shall be able to mark the auction as "Sold".
* 1.2.6.1.3: System shall show that the auction is now completed if it is marked as "Sold" by the artist.

### 1.2.7 Recommendation

* 1.2.7.1: System shall be able to recommend users artworks or artists based on their activities
* 1.2.7.2: System shall be able to recommend the user events using the data about the events attended by the user.

### 1.2.8 Artistic Value Calculation
* 1.2.8.1: System shall calculate artistic values of its users so that additional functionalities are provided to those users who have sufficient artistic value.
    * 1.2.8.1.1: The artistic value calculations include the number of online galleries hosted and the interaction those online galleries have got
    * 1.2.8.1.2: The artistic value calculations include the number of physical exhibitions attended and the interest in those physical exhibitions
    * 1.2.8.1.3: The artistic value calculations include the number of artworks published on the online platform and the interaction those artworks have got
    * 1.2.8.1.4: The artistic value calculations include the participation in the discussions that take place on the online platform

* 1.2.8.2: Custom coefficients shall be used to calculate a user's activity points.

### 1.2.9 Annotations
* 1.2.9.1: System shall allow registered users to create hyperlink for a text segment that they write. [1.1.13.1]
    * 1.2.9.1.1: System shall allow registered users to create hyperlink for a text segment that they write in their discussion post.[1.1.13.1.1]
    * 1.2.9.1.2: System shall allow registered users to create hyperlink for a text segment that they write in comment sections for exhibitions and art items.[1.1.13.1.2]
    * 1.2.9.1.3: System shall allow artists to create hyperlink for a text segment they write in their own exhibitions' descriptions and online galleries' descriptions.[1.1.13.1.3]
    * 1.2.9.1.4: System shall allow artists to create hyperlink for a text segment they write in their own art items' descriptions.[1.1.13.1.4]
* 1.2.9.2: System shall allow registered users to annotate content with customized textual data.[1.1.13.2]
    * 1.2.9.2.1: System shall allow registered users to annotate discussion posts they create with corresponding customized textual data.[1.1.13.2.1]
    * 1.2.9.2.2: System shall allow registered users to annotate the exhibitions and online galleries they create with corresponding customized textual data.[1.1.13.2.2]
    * 1.2.9.2.3: System shall allow registered users to annotate their own art items with corresponding customized textual data.[1.1.13.2.3]
* 1.2.9.1.3: System shall allow registered users to bookmark discussion posts, art items, exhibitions and online galleries. [1.1.13.3]

### 1.2.10 Search and Filter
* 1.2.10.1: System shall include a semantic search system that associates a query with content on the website based on similarity. Content of the website refers to the exhibitions, art items, uesrs and discussions.
* 1.2.10.2: System shall be able to filter semantic search results based on different features. These features shall include: location, date, artist.

# 2\. Non-Functional Requirements

## 2.1 Annotations

* 2.1.1 Annotations shall comply with the [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/#annotations
).
* 2.1.2 Annotations shall follow [W3C standards](https://www.w3.org/TR/annotation-model/#annotations
).

## 2.2 Accessibility
* 2.2.1 Platform shall support English language.
* 2.2.2 Platform shall be accessible via a web browser and an android device.
    * 2.2.2.1 Platform shall support modern web browsers (Chrome, Opera, Safari, Firefox, Edge)
    * 2.2.2.2 Platform shall support Android version 10 or above.
    * 2.2.2.3 The size of android application should be less than 200MB.
* 2.2.3 The user interface of the platform (color theme, design etc.) shall not obscure the artworks displayed on the screen. The design shall emphasize and bring the displayed artworks into the forefront.

## 2.3 Performance and Reliability
* 2.3.1 The uptime shall be at least 99%.
* 2.3.2 The response time shall be as short as possible(maximum limit 3 sec).
* 2.3.3 The platform shall support at least 5000 users actively using it at the same time.
* 2.3.4 The platform shall have 85 percent maintainability for 24 hours.

## 2.4 Security
* 2.4.1 The platform shall support HTTPS protocol
* 2.4.2 The passwords of users shall be encrypted in the database
* 2.4.3 The password shall be at least 8 characters long, with at least 1 uppercase letter, 1 lowercase letter and 1 special symbol.
* 2.4.4 A verification email shall be sent for the verification of the user email address.

## 2.5 Legal and Ethical Issues
* 2.5.1 Usage of personal information should shall comply with the rules of [GDPR](https://gdpr.eu/) and [KVKK](https://www.kvkk.gov.tr/).
* 2.5.2 Users shall read and accept “Terms of Use” and “Privacy Policy” before signing up

