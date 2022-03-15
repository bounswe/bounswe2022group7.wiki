# Table of Contents
* Glossary
* 1\. Functional Requirements
  * 1.1. User Requirements
    * 1.1.1. Sign Up
    * 1.1.2. Sign In
    * 1.1.3. Guest Users
    * 1.1.4. Registered Users
    * 1.1.5. Artist Profiles
    * 1.1.6. General User Profiles
    * 1.1.7. Communication
    * 1.1.8. Commenting and Rating Art Galleries
    * 1.1.9. Artist Panel
  * 1.2. System Requirements
    * 1.2.1. Recommendation
    * 1.2.2. Homepage
    * 1.2.3. Profile Page
    * 1.2.4 Notifications
    * 1.2.5 Events
    * 1.2.6 Forum and Discussions
    * 1.2.7 Exhibitions Page
    * 1.2.8 Features
    * 1.2.9 Verification
    * 1.2.10 Transaction
    * 1.2.11 Geotagging
    * 1.2.12 Copyright
    * 1.2.13 History
    * 1.2.14 Search
    * 1.2.15 User Ranks
    * 1.2.16 Security

* 2\. Non-Functional Requirements
  * 2.1 Annotations
  * 2.2 Accessibility
  * 2.3 Performance and Reliability
  * 2.4 Security
  * 2.5 Legal and Ethical Issues

# Glossary
* **Guest User**: Visitors with restricted abilities who do not have an account on the platform.
* **Home Page**: The main page of the platform which welcomes the users. 
* **Registered User**: Users who have signed in with an email address and password to the platform.

# 1. Functional Requirements
## 1.1. User Requirements
### 1.1.1. Sign Up
* Guest users shall be able to register for an account by providing an email address and a password.
* Duplicate email addresses shall not be accepted.
* Guest users who are trying to sign up shall also pick a unique username to complete the registration process.
* Duplicate usernames shall not be accepted.
* Guest users could provide extra information while signing up, like name, surname, location, age.
* Guest users shall choose their account type, "Artist" or a "Regular User" _(this statement may subject to change, and it is open for discussion)_.
* Users shall be able to delete their accounts without any requisites, anytime.

### 1.1.2. Sign In
* Users shall be able to sign in using their email and password combination, or username and password combination.
* Users shall be able to sign out without a restriction.

### 1.1.3. Guest Users
* Guest Users shall not be able to update any piece of information on the platform. They can only view some parts of the content.

### 1.1.4. Registered Users
* Registered users might have different authorizations over the content available on the platform according to their account type, account status etc.
* Registered users shall be able to follow other registered users.

### 1.1.5. Artist Profiles
### 1.1.6. General User Profiles
### 1.1.7. Communication
### 1.1.8. Commenting and Rating Art Galleries
### 1.1.9. Artist Panel
### 1.1.10 Home Page
* The home page of the platform shall highlight the most popular artworks and events of the previous week as well as the events in the coming days that are highly anticipated by the users for the guests.
* The home page shall be customized for registered users with upcoming events and artworks by followed users. It should also display some of the content displayed to the guest users.

## 1.2. System Requirements
### 1.2.1. Searching/Filtering/Sorting Art Galleries
* Users shall be able to search an art event according to different features. It shall be possible to search an art gallery/event according to whether it is online or offline, its location, the date and time that it's happening, the artist/curator of it.
* Users shall be able to look for art galleries in the map.
* Users shall be able to search for the art galleries that are close to them.
* Users shall be able to view all art galleries that are curated by a specific artist.
* Users shall be able to search for the art galleries that their friends or the users that they follow are attending.

### 1.2.2 HomePage

### 1.2.3 ProfilePage

### 1.2.4 Notifications
* System shall notify the followers of an artist of the artist’s events.

### 1.2.5. Events
* System shall provide artist to create art event
    * Events include exhibitions in physical world.

### 1.2.6. Forum and Discussions
* System shall provide text editor for discussing and commenting on art items.
* System shall provide text editor for writing discussion posts and tracking them.

### 1.2.7. Exhibitions Page
* System shall provide sharing art items for users.
* System shall provide two options for exhibiting items in 7.1: single user exhibition or collaborative exhibition

### 1.2.8. Features

### 1.2.9. Verification
* System shall verify the account in case of a verification claim
    * System shall verify the account in case of a verification claim

### 1.2.10. Transaction
* System shall provide selling copyrighted artwork for art
    * System shall provide selling copyrighted artwork for art
* System shall provide buying copyrighted artwork for clients
    * System shall provide client offering price for a copyrighted artwork.
* System shall provide bidding system for the transaction between 10.1 and 10.2.

### 1.2.11 Geotagging
* System should record the location of a user - which is the location of the event - when s/he attends an event s/he has been notified of.

### 1.2.12 Copyright
* System should issue copyright on artist’s demand to his/her art piece.
* System should provide report mechanism to query on copyright given in 12.1 for collective precision.

### 1.2.13 History
* System should keep logs of user activities and geotags.

### 1.2.14 Search
* System should provide semantic search on text items in 6.2 (including the main body of the discussion posts and titles of the discussions).

### 1.2.15 User Ranks
* System shall calculate a level value for each user, the calculation method considering number of comments, number of shares on the platform.

### 1.2.16 Security
* System should provide protection for personal data.
* System should provide protection for users’ contact information.
* System should guard copyrights for an art item.
* System should guard licensing considerations for an art item.


# 2\. Non-Functional Requirements

## 2.1 Annotations

* 2.1.1 Annotations shall comply with the [W3C Web Annotation Data Model]().
* 2.1.2 Annotations shall follow [W3C standards]().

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
* 2.4.4 A verification email shall be sent for the verification of the user email adress

## 2.5 Legal and Ethical Issues
* 2.5.1 Usage of personal information should shall comply with the rules of [GDPR](https://gdpr.eu/) and [KVKK](https://www.kvkk.gov.tr/).
* 2.5.2 Users shall read and accept “Terms of Use” and “Privacy Policy” before signing up

