# List Of Contents

- [1. Group Milestone Review](#1-group-milestone-review)
  * [1.1. Executive Summary](#11-executive-summary)
  * [1.2. Summary of work performed by each team member](#12-summary-of-work-performed-by-each-team-member)
    + [Sabri Mete Akyüz](#sabri-mete-akyüz)
    + [Enes Aydoğduoğlu](#enes-aydoğduoğlu)
    + [Erim Erkin Doğan](#erim-erkin-doğan)
    + [Güney İzol](#güney-İzol)
    + [Ali Can Milani](#ali-can-milani)
    + [Başak Önder](#başak-önder)
    + [Cahid Arda Öz](#cahid-arda-öz)
    + [Musa Şimşek](#musa-şimşek)
    + [Atilla Türkmen](#atilla-türkmen)
    + [Can Atakan Uğur](#can-atakan-uğur)
    + [Demet Yayla](#demet-yayla)
  * [1.3. Progress According to Requirements](#13-progress-according-to-requirements)
  * [1.4. API Endpoints](#14-api-endpoints)
  * [1.5. User Interface & User Experience](#15-user-interface---user-experience)
  * [1.6. Annotations](#16-annotations)
  * [1.7. Standards](#17-standards)
  * [1.8. Scenarios](#18-scenarios)
- [2. Project Artifacts](#2-project-artifacts)
  * [2.1. Manuels](#21-manuels)
  * [2.2. Software Requirements Specification](#22-software-requirements-specification)
  * [2.3. Software Design Documents](#23-software-design-documents)
  * [2.4. User Scenarios And Mockups](#24-user-scenarios-and-mockups)
  * [2.5. Project Plan](#25-project-plan)
  * [2.6. Unit Tests](#26-unit-tests)
- [3. Individual Contribution Reports](#3-individual-contribution-reports)
  * [Sabri Mete Akyüz](#sabri-mete-akyüz-1)
  * [Enes Aydoğduoğlu](#enes-aydoğduoğlu-1)
  * [Erim Erkin Doğan](#erim-erkin-doğan-1)
  * [Güney İzol](#güney-İzol-1)
  * [Ali Can Milani](#ali-can-milani-1)
  * [Başak Önder](#başak-önder-1)
  * [Cahid Arda Öz](#cahid-arda-öz-1)
  * [Musa Şimşek](#musa-şimşek-1)
  * [Atilla Türkmen](#atilla-türkmen-1)
  * [Can Atakan Uğur](#can-atakan-uğur-1)
  * [Demet Yayla](#demet-yayla-1)

# 1. Group Milestone Review

## 1.1. Executive Summary

## 1.2. Summary of work performed by each team member

### Sabri Mete Akyüz

### Enes Aydoğduoğlu

### Erim Erkin Doğan

### Güney İzol

### Ali Can Milani

### Başak Önder

### Cahid Arda Öz

### Musa Şimşek

### Atilla Türkmen

### Can Atakan Uğur

### Demet Yayla

## 1.3. Progress According to Requirements

We have changed our requirements and project plan after milestone 1. Furthermore, all deliverables were submitted in time. 

The evaluation for status of the each deliverable can be seen below.
#### Software Requirements Specification
We have simplified our requirements about annotations. Specifically 1.1.13.1 and 1.1.13.2 which allowed annotations by user type. Now all users are allowed to annotate all text and images.
#### Project Plan
We updated our project plan according to what we implemented between milestone 1 and milestone 2.
#### Individual Contribution Reports
Each member filled their own contributions and we submitted it before the decided deadline.


## 1.4. Progress According to Requirements

## 1\. Functional Requirements

### 1.1.1. Sign Up

| Requirement | Status |
| ----- | ------|
| 1.1.1.1: Guest users shall be able to register for an account by providing an email address and a password. | Completed |
| 1.1.1.2: Duplicate email addresses shall not be accepted. | Completed |
| 1.1.1.3: Guest users who are trying to sign up shall also pick a unique username to complete the registration process. | Completed |
| 1.1.1.4: Duplicate usernames shall not be accepted. | Completed |
| 1.1.1.5: Guest users could provide extra information while signing up, like name, surname, location, age. | Completed |
| 1.1.1.6: Guest users shall choose their account type, "Artist" or a "Regular User". | Completed |
|1.1.1.7: Users shall be able to change their email address and password, anytime.|Not implemented|
|1.1.1.8: Users shall be able to delete their accounts without any requisites, anytime.|Not implemented|

### 1.1.2. Sign In

| Requirement | Status |
| ----- | ------|
| 1.1.2.1: Users shall be able to sign in using their email and password combination.|Completed|
| 1.1.2.2: Users shall be able to sign out without a restriction.|Completed|
|1.1.2.3: Users shall be able to use "Remember Me" option when signing in. This way, they will automatically be signed in when they access the platform|Not implemented|

### 1.1.3. Guest Users

| Requirement | Status |
| ----- | ------|
| 1.1.3.1: Guest Users shall be able to view profile pages, art items, pages of online/physical exhibitions. |Completed|
|1.1.3.2: Guest Users shall be able to use the search/filter functionality.|Completed|
| 1.1.3.3: Guest Users shall not be able to make any changes in the state of the system. |Completed| 


### 1.1.4 Comments

| Requirement | Status |
| ----- | ------|
| 1.1.4.1: Registered users and artists shall be able to view comments that belong to art items or exhibitions |Completed|
| 1.1.4.2: Registered users and artists shall be able to create comments on the discussion page. |Completed|
| 1.1.4.2.1: Registered users and artists shall be able to edit their comments in the discussion page. |Completed|
|1.1.4.2.2: Registered users and artists shall be able to remove their comments in the discussion page.|Not implemented|

### 1.1.5 Events

| Requirement | Status |
| ----- | ------|
| 1.1.5.1: Artists shall be able to arrange physical events |Completed|
|1.1.5.2: Artists shall be able to edit events|Not implemented|
|1.1.5.3: Artists shall be able to remove events they created.|Implemented but not working|
|1.1.5.4: Artists shall be able to arrange Online Galleries using the platform|Completed|
|1.1.5.4.1: Artists shall be able to add art items to Online Galleries.|Not implemented|
|1.1.5.4.2: Artists shall be able to remove art items from Online Galleries.|Not implemented|
|1.1.5.4.3: Artists shall be able to indicate and link an outside platform for their Online Galleries if they choose to host it in another platform.|Completed|
| 1.1.5.5: Artists shall be able to arrange **Physical Exhibitions** using the platform.|Completed|
|1.1.5.5.1: Artists shall be able to mark event location in Physical Exhibitions via using geotagging.|Completed|
| 1.1.5.5.1: Artists shall be able to mark event location in Physical Exhibitions via using geotagging. |Completed|
|1.1.5.6: Users shall be able to indicate that their participation in the event.|Completed|
|1.1.5.7: Users shall be able to cancel their participation to a event.|Completed|
|1.1.5.8: Users shall be notified when an event is created by a followed artist.|Not implemented|


### 1.1.6 Copyright
| Requirement | Status |
| ----- | ------|
|1.1.6.1: Artists shall be able to demand copyright protection for their art items|Completed|
|1.1.6.2: Users and artists shall be able to report infringements of copyright|Completed|

**PS:** For 1.1.6.1, in our system copyright is given by default and its validity is guaranteed with 1.1.6.2.

### 1.1.7 Account Verification
| Requirement | Status |
| ----- | ------|
|1.1.7.1: Users shall be able to apply to be verified.|Not implemented|

### 1.1.8 Bidding
| Requirement | Status |
| ----- | ------|
|1.1.8.1: Artists shall be able to sell their copyrighted art items with a bidding system.|Completed|
|1.1.8.2: Users and artists shall be able to bid for art items on the bidding system.|Completed|
|1.1.8.2.1: An artist shall be able to determine a minimum limit that buyer can't bid below.|Not implemented|
|1.1.8.2.2: Bidders shall not be able to bid below the last offer but can increase it.|Completed|
|1.1.8.3: If an artist accepts an offer given, s/he can put a deadline for the owner of the winning offer to complete the payment so that fake bids, bid rigging, etc. can be prevented.|Completed|
|1.1.8.4: Artists shall not be able to end the bidding by withdrawing the item and not selling it at all.|Not implemented|

**PS:** 
- 1.1.8.1 doesn't provide an interface for spesifically monetary procedures. It provides a medium of communication via comments and bidding button.
- 1.1.8.3 can also be provided via comments and auction start-end auction buttons. When "end the auction" button is pressed, the highest offer data is preserved and is displayed when "start auction" button is pressed again.

### 1.1.9 Home Page

| Requirement | Status |
| ----- | ------|
| 1.1.9.1: The home page shall highlight the most popular artworks and events of the previous week as well as the events in the coming days that are highly anticipated by the users for the guests.|Completed|
|1.1.9.2: The home page shall be customized for registered users with upcoming events and artworks of the followed artists.|Completed|
|1.1.9.3: Guest users shall be able to see popular artworks and events in the home page.|Half completed|

**PS:**
- In 1.1.9.3, the events and artworks being "popular" is not provided, all events and art items are demonstrated to them.

### 1.1.10 Profile Page

| Requirement | Status |
| ----- | ------|
| 1.1.10.1 Followers and the users that a certain user follows shall be visible in his/her profile page.|Completed|
|1.1.10.2 The physical exhibitions/online galleries that a user is attending shall be visible in his/her profile page.|Completed|
| 1.1.10.3 The profile page shall include name, surname, location, username and profile picture.|Completed|
|1.1.10.4 The profile page shall include the art items that the user has made a bid for.|Completed|
|1.1.10.5 The profile page shall include the verification status of the user.|Not implemented|
| 1.1.10.6 The users shall be able to edit the information included in their profile pages.|Completed|
| 1.1.10.7 Art items that an artist have shall be visible in his/her profile page.|Completed|


### 1.1.11 Reporting and Blocking
| Requirement | Status |
| ----- | ------|
|1.1.11.1 Users shall be able to block any other user as they would like.|Not implemented|
|1.1.11.2 Users shall be able to unblock the users that they have previously blocked as they would like.|Not implemented|
|1.1.11.3 Users shall be able to report the art works and the artists for copyright infringement by filling the details about the original art work.|Completed|

### 1.1.12 Communications
| Requirement | Status |
| ----- | ------|
|1.1.12.1: Registered users and artists shall be able to follow other users.|Completed|
|1.1.12.2: Registered users and artists shall be notified about activities done by followed users.|Not implemented|

### 1.1.13 Annotations

| Requirement | Status |
| ----- | ------|
|1.1.13.1: Users shall be able to annotate text content on the platform. (Should be marked as In progress)|Completed|
|1.1.13.2: Users shall be able to annotate images on the platform. (Should be marked as In progress)|Completed|
|1.1.13.3: Registered users shall be able to bookmark discussion comments, art items, exhibitions and online galleries.|Completed| //Erroneous

### 1.1.14 Search and Filter
| Requirement | Status |
| ----- | ------|
|1.1.14.1: Guest and registered users shall be able to use the search bar to semantically search for exhibitions, art items, users, comments on the discussion page
|Completed| //not semantic
|1.1.14.2: Guest and registered users shall be able to filter the search results based on artist, location, date.|Not implemented|

### 1.1.15 Admin User

| Requirement | Status |
| ----- | ------|
|1.1.15.1: Admin user shall be able to view the copyright infringement reports.|Completed|
|1.1.15.2: Admin user shall be able to accept or reject a copyright infringement report. When the report is accepted, the art item will be removed.|Completed|
|1.1.15.3: Admin user shall be able to remove events from the platform.|Completed|
|1.1.15.4: Admin user shall be able to remove replies from comments.|Completed|

**PS:**
- Our admin user in system does not use an application or web interface to do any of these. S/he do this via database workbench.They examine the reports table and on decision, may take the actions mentioned in above requirements under admin user.

### 1.2 System Requirements
| Requirement | Status |
| ----- | ------|
|1.2.1.1: System shall keep track of the artists followed by the user or artist.|Completed|
|1.2.1.2: System shall track certain activities and calculate interaction level|Completed|
|1.2.1.3: System shall keep track of number of followers, number of copyrighted items and number of art exhibitions. Using these data, system shall calculate a popularity level.|Not yet started|
|1.2.1.6: System shall enable or disable a user's certain activities according to the user's level.|Not yet started|
|1.2.2.1: System shall keep track of the geotagging information of the physically held events. This information will be used to infer the location of the events by search engine.|Completed|
|1.2.3.1: When a user or an artist applies to be verified, system shall be able to verify their account based on calculated artistic values. (See the glossary for the definition of artistic values and the factors that affect the calculations.)|Not yet started|
|1.2.4.1: System shall end the auction after some time, say 1 day|Not yet started|
|1.2.5.1: System shall be able to recommend users artworks or artists based on their activities|Not yet started|
|1.2.5.2: System shall be able to recommend the user events using the data about the events attended by the user.|Not yet started|
|1.2.6.1: System shall calculate artistic values of its users so that additional functionalities are provided to those users who have sufficient artistic value.|Not yet started|
|1.2.6.2: Custom coefficients shall be used to calculate a user's activity points.|Not yet started|

## 2\. Non-Functional Requirements

### 2.1 Annotations

| Requirement | Status |
| ----- | ------|
| 2.1.1 Annotations shall comply with the [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/#annotations).|In progress|
| 2.1.2 Annotations shall follow [W3C standards](https://www.w3.org/TR/annotation-model/#annotations).|In progress|

### 2.2 Accessibility

| Requirement | Status |
| ----- | ------|
| 2.2.1 Platform shall support English language. |Completed|
| 2.2.2 Platform shall be accessible via a web browser and an android device. |Completed|
| 2.2.2.1 Platform shall support modern web browsers (Chrome, Opera, Safari, Firefox, Edge) |Completed|
| 2.2.2.2 Platform shall support Android version 10 or above. |Completed|
| 2.2.2.3 The size of android application should be less than 200MB. |Completed|
| 2.2.3 The user interface of the platform (color theme, design etc.) shall not obscure the artworks displayed on the screen. The design shall emphasize and bring the displayed artworks into the forefront.|Completed|

### 2.3 Performance and Reliability

| Requirement | Status |
| ----- | ------|
| 2.3.1 The uptime shall be at least 99%. |Completed|
| 2.3.2 The response time shall be as short as possible(maximum limit 3 sec). |In progress|
| 2.3.3 The platform shall support at least 5000 users actively using it at the same time. |In progress|
| 2.3.4 The platform shall have 85 percent maintainability for 24 hours. |Completed|

### 2.4 Security

| Requirement | Status |
| ----- | ------|
| 2.4.1 The platform shall support HTTPS protocol |Completed|
| 2.4.2 The passwords of users shall be encrypted in the database |Completed|
| 2.4.3 The password shall be at least 8 characters long, with at least 1 uppercase letter, 1 lowercase letter and 1 special symbol. |Completed|
| 2.4.4 A verification email shall be sent for the verification of the user email address. |Completed|

### 2.5 Legal and Ethical Issues

NOT YET STARTED



## 1.4. API Endpoints

## 1.5. User Interface & User Experience

## 1.6. Annotations

## 1.7. Standards

## 1.8. Scenarios

# 2. Project Artifacts

## 2.1. Manuels

## 2.2. Software Requirements Specification

## 2.3. Software Design Documents

## 2.4. User Scenarios And Mockups

## 2.5. Project Plan

## 2.6. Unit Tests

# 3. Individual Contribution Reports

## Sabri Mete Akyüz

## Enes Aydoğduoğlu

## Erim Erkin Doğan

## Güney İzol

## Ali Can Milani

## Başak Önder

## Cahid Arda Öz

## Musa Şimşek

## Atilla Türkmen

## Can Atakan Uğur

## Demet Yayla
