# Practice App API

You can also view the online version of the API documentation [here](http://3.121.123.234/apidocs/).

<a name="overview"></a>
## Overview
API for Practice Application of Group 7. A collaborative art platform, ArtShare.


### Version information
*Version* : 1.0


<a name="paths"></a>
## Paths
<a name="api-art_galleries-get"></a>
<details><summary><h3>Endpoint to view 5 available art galleries</h3></summary>

```HTTP
GET /api/art_galleries
```


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|The sign up was successful.|< [Response 200](#api-art_galleries-get-response-200) > array|

<a name="api-art_galleries-get-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**address**  <br>*optional*|Address of the art gallery  <br>**Example** : `"Suite 867 8602 Schroeder Point, East Guillermo, NE 00680-8089"`|string|
|**name**  <br>*optional*|Name of the art gallery  <br>**Example** : `"West Loriaview Art Gallery"`|string|


</details>

<a name="api-art_item-post"></a>
<details><summary><h3>Endpoint to create an art item object</h3></summary>

```HTTP
POST /api/art_item
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**content_uri**  <br>*required*|The link to the resource file of the art item (image, gif, etc.)|string|
|**Body**|**description**  <br>*required*|The informative text about the art item|string|
|**Body**|**name**  <br>*required*|Name of the art item|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|Art item with the given data is successfully created.|[Response 201](#api-art_item-post-response-201)|
|**400**|Missing required parameters.|No Content|
|**401**|Access token is missing or invalid.|No Content|
|**409**|Duplicate art item tried to be created.|No Content|

<a name="api-art_item-post-response-201"></a>
**Response 201**

|Name|Description|Schema|
|---|---|---|
|**id**  <br>*required*|ID of the newly created art item  <br>**Example** : `37`|integer|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-art_item-art_item_id-get"></a>
<details><summary><h3>Endpoint to fetch an art item with a given ID</h3></summary>

```HTTP
GET /api/art_item/{art_item_id}
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**art_item_id**  <br>*required*|ID of the art item|integer|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Art item with the given ID is successfully fetched.|[Response 200](#api-art_item-art_item_id-get-response-200)|
|**404**|There are no art items with the given ID.|No Content|

<a name="api-art_item-art_item_id-get-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**content_uri**  <br>*required*|The link to the resource file of the art item (image, gif, etc.)  <br>**Example** : `"https://en.wikipedia.org/wiki/The_Starry_Night#/media/File:Van_Gogh_-_Starry_Night_-_Google_Art_Project.jpg"`|string|
|**creation_date**  <br>*required*|The date when the art item is created  <br>**Example** : `"2022-05-17"`|string|
|**creator_artist**  <br>*required*|User ID of the creator of the art item  <br>**Example** : `29`|integer|
|**description**  <br>*required*|The informative text about the art item  <br>**Example** : `"The Starry Night is an oil-on-canvas painting by the Dutch Post-Impressionist painter Vincent van Gogh."`|string|
|**dominant_colors**  <br>*required*|List of the dominant colors in the art item's content.  <br>**Example** : `[ "orange crush", "graphite" ]`|< string > array|
|**id**  <br>*required*|ID of the art item  <br>**Example** : `37`|integer|
|**name**  <br>*required*|Name of the art item  <br>**Example** : `"The Starry Night"`|string|

</details>

<a name="api-copyright-post"></a>
<details><summary><h3>Endpoint to create an copyright report object</h3></summary>

```HTTP
POST /api/copyright
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**description**  <br>*required*|The informative text about the report|string|
|**Body**|**infringement_art_item_id**  <br>*required*|ID of the infringement art item|string|
|**Body**|**original_art_item_id**  <br>*required*|ID of the original art item|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|Report with the given data is successfully created.|[Response 201](#api-copyright-post-response-201)|
|**400**|Original art item and infringement art item must be different.|No Content|
|**404**|Art Item with id : <art_item_id> does not exists.|No Content|

<a name="api-copyright-post-response-201"></a>
**Response 201**

|Name|Description|Schema|
|---|---|---|
|**id**  <br>*required*|ID of the newly created report  <br>**Example** : `5`|integer|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-copyright-delete"></a>
<details><summary><h3>Endpoint to remove an reported art item object</h3></summary>

```HTTP
DELETE /api/copyright
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**art_item_id**  <br>*required*|ID of the reported art item|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Reported art item is successfully removed.|[Response 200](#api-copyright-delete-response-200)|
|**400**|You have not provided some of the required fields.|No Content|
|**404**|There are no Art Item with the id  <art_item_id>.|No Content|

<a name="api-copyright-delete-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**id**  <br>*required*|ID of the removed art item  <br>**Example** : `46`|integer|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-copyright-report_id-get"></a>
<details><summary><h3>Endpoint to fetch an copyright report with a given ID</h3></summary>

```HTTP
GET /api/copyright/{report_id}
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**report_id**  <br>*required*|ID of the Copyright Infringement Report|integer|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Copyright Infringement Report with the given ID is successfully fetched.|[Response 200](#api-copyright-report_id-get-response-200)|
|**404**|There are no reports with the id <report_id>.|No Content|

<a name="api-copyright-report_id-get-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**creation_date**  <br>*required*|The date when the report is created  <br>**Example** : `"2022-05-17"`|string|
|**creator**  <br>*required*|User ID of the report creator  <br>**Example** : `2`|integer|
|**creator_name**  <br>*required*|Name of the report creator  <br>**Example** : `"Brian Tennison"`|string|
|**description**  <br>*required*|The informative text about the report  <br>**Example** : `"These two art items are too similar, there might be a copyright infringement."`|string|
|**id**  <br>*required*|ID of the report  <br>**Example** : `5`|integer|
|**infringement_art_creation_date**  <br>*required*|The date when the infringement art item is created  <br>**Example** : `"2022-05-19"`|string|
|**infringement_art_item_id**  <br>*required*|ID of the infringement art item  <br>**Example** : `46`|integer|
|**infringement_art_name**  <br>*required*|Name of the infringement art item  <br>**Example** : `"The Starry Night Recreation"`|string|
|**infringement_art_uri**  <br>*required*|The link to the resource file of the infringement art item (image, gif, etc.)  <br>**Example** : `"https://cdn.shopify.com/s/files/1/0839/9135/products/Starry_Night_final_large.jpg?v=1438585349"`|string|
|**original_art_creation_date**  <br>*required*|The date when the original art item is created  <br>**Example** : `"2022-05-17"`|string|
|**original_art_item_id**  <br>*required*|ID of the original art item  <br>**Example** : `37`|integer|
|**original_art_name**  <br>*required*|Name of the original art item  <br>**Example** : `"The Starry Night"`|string|
|**original_art_uri**  <br>*required*|The link to the resource file of the original art item (image, gif, etc.)  <br>**Example** : `"https://en.wikipedia.org/wiki/The_Starry_Night#/media/File:Van_Gogh_-_Starry_Night_-_Google_Art_Project.jpg"`|string|
|**similarity_score**  <br>*required*|Number that shows the similarity between the reported art items, Smaller the value, similar the images  <br>**Example** : `5`|integer|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-event-post"></a>
<details><summary><h3>Endpoint to create an event object</h3></summary>

```HTTP
POST /api/event
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**city**  <br>*required*|City where the event takes place|string|
|**Body**|**date**  <br>*required*|Date of the event|string|
|**Body**|**description**  <br>*required*|The informative text about the art item|string|
|**Body**|**poster_link**  <br>*required*|Link to the event poster|string|
|**Body**|**title**  <br>*required*|Title of the event|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|Event with the given data is successfully created.|[Response 201](#api-event-post-response-201)|
|**400**|Date you have entered is not valid. Format is "%Y-%m-%d". You entered "<DATE>".|No Content|
|**401**|Missing Authorization Header|No Content|
|**409**|Please enter a title that doesn't exist in the platform.|No Content|

<a name="api-event-post-response-201"></a>
**Response 201**

|Name|Description|Schema|
|---|---|---|
|**id**  <br>*required*|ID of the newly created event  <br>**Example** : `2`|integer|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-event-event_id-get"></a>
<details><summary><h3>Endpoint to fetch an event with a given ID</h3></summary>

```HTTP
GET /api/event/{event_id}
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**event_id**  <br>*required*|ID of the event|integer|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Art item with the given ID is successfully fetched.|[Response 200](#api-event-event_id-get-response-200)|
|**404**|There are no events with the id <event_id>.|No Content|

<a name="api-event-event_id-get-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**artist_id**  <br>*required*|ID of the creator artist  <br>**Example** : `2`|integer|
|**artist_name**  <br>*required*|Name of the artist  <br>**Example** : `"Ivan Aivazovsky"`|string|
|**city**  <br>*required*|City where the event takes place  <br>**Example** : `"Istanbul"`|string|
|**date**  <br>*required*|Date of the event  <br>**Example** : `"Fri, 01 Apr 2022 00:00:00 GMT"`|string|
|**description**  <br>*required*|The informative text about the event  <br>**Example** : `"An event to feel as if you are cruising in the ocean without setting foot on a boat."`|string|
|**id**  <br>*required*|Id of the event  <br>**Example** : `3`|integer|
|**poster_link**  <br>*required*|Link to the event poster  <br>**Example** : `"https://en.wikipedia.org/wiki/Ivan_Aivazovsky#/media/File:Aivazovsky_-_Self-portrait_1874.jpg"`|string|
|**title**  <br>*required*|Title of the event.  <br>**Example** : `"The Aivazovsky Day"`|string|
|**weather**  <br>*required*|Information about the current weather at the event location|[weather](#api-event-event_id-get-weather)|

<a name="api-event-event_id-get-weather"></a>
**weather**

|Name|Description|Schema|
|---|---|---|
|**temp**  <br>*optional*|Temparature at the event location  <br>**Example** : `"13.17 C"`|string|
|**weather**  <br>*optional*|Description of the weather condition  <br>**Example** : `"Rain"`|string|

</details>

<a name="api-forum_comment_post-post"></a>
<details><summary><h3>Endpoint to create a forum post comment object</h3></summary>

```HTTP
POST /api/forum_comment_post
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**content_uri**  <br>*required*|The link to the image to be attached to the comment (image, gif, etc.)|string|
|**Body**|**parent_post**  <br>*required*|ID of the parent forum post|integer|
|**Body**|**text**  <br>*required*|The body of the comment to be posted under the discussion post|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|A comment with the given data is successfully created.|[Response 201](#api-forum_comment_post-post-response-201)|
|**400**|Missing required parameters.|No Content|
|**401**|Access token is missing or invalid.|No Content|

<a name="api-forum_comment_post-post-response-201"></a>
**Response 201**

|Name|Description|Schema|
|---|---|---|
|**id**  <br>*required*|ID of the newly created comment  <br>**Example** : `15`|integer|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-forum_get-get"></a>
<details><summary><h3>Endpoint to fetch all forum posts in database.</h3></summary>

```HTTP
GET /api/forum_get/
```


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Forum posts in database are successfully fetched.|[Response 200](#api-forum_get-get-response-200)|
|**500**|Error while extracting posts from database.|No Content|

<a name="api-forum_get-get-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**results**  <br>*required*|Array of all forum posts in database.  <br>**Example** : `""`|< object > array|

</details>

<a name="api-forum_post-post"></a>
<details><summary><h3>Endpoint to create a new forum post</h3></summary>

```HTTP
POST /api/forum_post/
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**content_uri**  <br>*optional*|The link to the resource file of the visual content being shared (image, gif, etc.)|string|
|**Body**|**description**  <br>*required*|The main textual body of the forum post.|string|
|**Body**|**title**  <br>*optional*|Title for the forum post|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|Forum post is successfully added to the cluster.|[Response 201](#api-forum_post-post-response-201)|
|**500**|Error recording post to database.|No Content|

<a name="api-forum_post-post-response-201"></a>
**Response 201**

|Name|Description|Schema|
|---|---|---|
|**id**  <br>*required*|ID of the newly created forum post.  <br>**Example** : `47`|integer|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-get_discussion_post-post_id-get"></a>
<details><summary><h3>Endpoint to fetch a forum post with a given ID</h3></summary>

```HTTP
GET /api/get_discussion_post/{post_id}
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**post_id**  <br>*required*|ID of the forum post|integer|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Forum post with the given ID is successfully fetched.|[Response 200](#api-get_discussion_post-post_id-get-response-200)|
|**404**|There is no forum post with the given ID.|No Content|

<a name="api-get_discussion_post-post_id-get-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**comments**  <br>*required*|a list of comments written under the forum post  <br>**Example** : `[ {<br>  "content_uri" : "https://random.imagecdn.app/500/150",<br>  "creation_date" : "Wed, 18 May 2022 00:00:00 GMT",<br>  "creator" : 5,<br>  "id" : 35,<br>  "name" : "Johnny Depp",<br>  "parent_post" : 7,<br>  "text" : "Great forum post!",<br>  "translation" : "Harika bir forum yazisi!"<br>} ]`|< [comments](#api-get_discussion_post-post_id-get-comments) > array|
|**post**  <br>*required*|Post information  <br>**Example** : `{<br>  "content_uri" : "https://random.imagecdn.app/500/150",<br>  "creation_date" : "Wed, 9 May 2022 00:00:00 GMT",<br>  "creator" : 9,<br>  "description" : "This is the description of the post",<br>  "id" : 23,<br>  "title" : "Starry Night",<br>  "user_name" : "Michael Jackson"<br>}`|[post](#api-get_discussion_post-post_id-get-post)|

<a name="api-get_discussion_post-post_id-get-comments"></a>
**comments**

|Name|Description|Schema|
|---|---|---|
|**content_uri**  <br>*required*|The link to the image attached to the comment (image, gif, etc.)  <br>**Example** : `"https://random.imagecdn.app/500/150"`|string|
|**creation_date**  <br>*required*|Date of creation of the comment  <br>**Example** : `"Wed, 15 May 2022 00:00:00 GMT"`|string|
|**creator**  <br>*required*|ID of the creator of the comment  <br>**Example** : `5`|integer|
|**id**  <br>*required*|ID of the comment  <br>**Example** : `35`|integer|
|**name**  <br>*required*|name of the creator of the comment  <br>**Example** : `"Johnny Depp"`|string|
|**parent_post**  <br>*required*|ID of the parent post  <br>**Example** : `7`|integer|
|**text**  <br>*required*|The body of the comment to be posted under the discussion post  <br>**Example** : `"Great forum post!"`|string|
|**translation**  <br>*required*|The turkish translation of the body of the comment posted under the discussion post  <br>**Example** : `"Harika bir forum yazisi!"`|string|

<a name="api-get_discussion_post-post_id-get-post"></a>
**post**

|Name|Description|Schema|
|---|---|---|
|**content_uri**  <br>*required*|The link to the image attached to the forum post (image, gif, etc.)  <br>**Example** : `"https://random.imagecdn.app/500/150"`|string|
|**creation_date**  <br>*required*|Date of creation of the forum post  <br>**Example** : `"Wed, 9 May 2022 00:00:00 GMT"`|string|
|**creator**  <br>*required*|ID of the creator of the post  <br>**Example** : `9`|integer|
|**description**  <br>*required*|Description of the forum post  <br>**Example** : `"This is the description of the post"`|string|
|**id**  <br>*required*|ID of the forum post  <br>**Example** : `23`|integer|
|**title**  <br>*required*|The title of the forum post  <br>**Example** : `"Starry Night"`|string|
|**user_name**  <br>*required*|The name of the user who created the forum post  <br>**Example** : `"Michael Jackson"`|string|

</details>

<a name="api-login-post"></a>
<details><summary><h3>Endpoint to login</h3></summary>

```HTTP
POST /api/login
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**email**  <br>*required*|Email of the new user|string|
|**Body**|**password**  <br>*required*|Password of the new user|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|The sign up was successful.|[Response 200](#api-login-post-response-200)|
|**401**|Incorrect email or password.|No Content|

<a name="api-login-post-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**access_token**  <br>*required*|An access token for the logged in user to access restricted content  <br>**Example** : `"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJodHRwczovL2V4YW1wbGUuYXV0aDAuY29tLyIsImF1ZCI6Imh0dHBzOi8vYXBpLmV4YW1wbGUuY29tL2NhbGFuZGFyL3YxLyIsInN1YiI6InVzcl8xMjMiLCJpYXQiOjE0NTg3ODU3OTYsImV4cCI6MTQ1ODg3MjE5Nn0.CA7eaHjIHz5NxeIJoFK9krqaeZrPLwmMmgI_XiQiIkQ"`|string|

</details>

<a name="api-participants-add-event_id-post"></a>
<details><summary><h3>Endpoint to add a participant to given event</h3></summary>

```HTTP
POST /api/participants/add/{event_id}
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**event_id**  <br>*required*|ID of the event|integer|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|User is added succesfully as participant to event.|[Response 201](#api-participants-add-event_id-post-response-201)|
|**404**|Event with given parameter ID cannot be found.|[Response 404](#api-participants-add-event_id-post-response-404)|
|**409**|Happens when the user already participates in the event.|[Response 409](#api-participants-add-event_id-post-response-409)|
|**500**|Server cannot process the call, there was an error probably regarding the database.|[Response 500](#api-participants-add-event_id-post-response-500)|

<a name="api-participants-add-event_id-post-response-201"></a>
**Response 201**

|Name|Description|Schema|
|---|---|---|
|**success**  <br>*required*|Success Message  <br>**Example** : `"Successfully added the participant."`|string|

<a name="api-participants-add-event_id-post-response-404"></a>
**Response 404**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"There are no events with the given ID."`|string|

<a name="api-participants-add-event_id-post-response-409"></a>
**Response 409**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"User already participating"`|string|

<a name="api-participants-add-event_id-post-response-500"></a>
**Response 500**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"There was an error adding the user as a participant to event."`|string|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-participants-remove-event_id-post"></a>
<details><summary><h3>Endpoint to remove participant(s) from given event</h3></summary>

```HTTP
POST /api/participants/remove/{event_id}
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**event_id**  <br>*required*|ID of the event|integer|
|**Body**|**participants**  <br>*optional*|An array to hold participant's ID|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Participants for event removed successfully.|[Response 200](#api-participants-remove-event_id-post-response-200)|
|**400**|Given request body was erroneous key/values were not matching with the schema.|[Response 400](#api-participants-remove-event_id-post-response-400)|
|**403**|Happens when the user tries to remove other participants and is not the creator.|[Response 403](#api-participants-remove-event_id-post-response-403)|
|**404**|Event with given parameter ID cannot be found.|[Response 404](#api-participants-remove-event_id-post-response-404)|
|**409**|Happens when the target user doesn;t participate in the event.|[Response 409](#api-participants-remove-event_id-post-response-409)|
|**500**|Server cannot process the call, there was an error probably regarding the database.|[Response 500](#api-participants-remove-event_id-post-response-500)|

<a name="api-participants-remove-event_id-post-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**success**  <br>*required*|Success Message  <br>**Example** : `"Successfully added the participant."`|string|

<a name="api-participants-remove-event_id-post-response-400"></a>
**Response 400**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"There was an error on key / value pairs on request body."`|string|

<a name="api-participants-remove-event_id-post-response-403"></a>
**Response 403**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"User is not the creator of the event"`|string|

<a name="api-participants-remove-event_id-post-response-404"></a>
**Response 404**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"There are no events with the given ID."`|string|

<a name="api-participants-remove-event_id-post-response-409"></a>
**Response 409**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"User does not participate in the event"`|string|

<a name="api-participants-remove-event_id-post-response-500"></a>
**Response 500**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"There was an error adding the user as a participant to event."`|string|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-participants-share-event_id-post"></a>
<details><summary><h3>Endpoint to get a share link for event with given ID</h3></summary>

```HTTP
POST /api/participants/share/{event_id}
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**event_id**  <br>*required*|ID of the event|integer|
|**Body**|**page_url**  <br>*required*|URL of the target|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Participants for event removed successfully.|[Response 200](#api-participants-share-event_id-post-response-200)|
|**400**|Given request body was erroneous key/values were not matching with the schema, or can be result of invalid link in the request.|[Response 400](#api-participants-share-event_id-post-response-400)|
|**404**|Event with given parameter ID cannot be found.|[Response 404](#api-participants-share-event_id-post-response-404)|
|**409**|A conflict happens on the API call|[Response 409](#api-participants-share-event_id-post-response-409)|
|**500**|API call from backend fails, link couldn't be created.|[Response 500](#api-participants-share-event_id-post-response-500)|
|**502**|An unexpected error occured on the server.|[Response 502](#api-participants-share-event_id-post-response-502)|

<a name="api-participants-share-event_id-post-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**share_link**  <br>*required*|Shortened URL  <br>**Example** : `"cutt.ly/ornek_link_addres"`|string|

<a name="api-participants-share-event_id-post-response-400"></a>
**Response 400**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"There was an error on key / value pairs on request body."`|string|

<a name="api-participants-share-event_id-post-response-404"></a>
**Response 404**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"There are no events with the given ID."`|string|

<a name="api-participants-share-event_id-post-response-409"></a>
**Response 409**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"The link is already shortened"`|string|

<a name="api-participants-share-event_id-post-response-500"></a>
**Response 500**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"Error when creating the share link. Try again later."`|string|

<a name="api-participants-share-event_id-post-response-502"></a>
**Response 502**

|Name|Description|Schema|
|---|---|---|
|**error**  <br>*required*|Error Message  <br>**Example** : `"Unexpected error"`|string|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-participants-event_id-get"></a>
<details><summary><h3>Endpoint to list all participants of an event with given ID.</h3></summary>

```HTTP
GET /api/participants/{event_id}
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**event_id**  <br>*required*|ID of the event|integer|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Participants for event found successfully.|[Response 200](#api-participants-event_id-get-response-200)|
|**404**|There are no events with the given ID."|No Content|

<a name="api-participants-event_id-get-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**event_title**  <br>*required*|Title of the event  <br>**Example** : `"Test Event"`|string|
|**is_creator**  <br>*required*|Parameter identifying if the user is the creator of the event.  <br>**Example** : `true`|boolean|
|**participants**  <br>*required*|An array containing id of all participants  <br>**Example** : `[ 1, 2, 29 ]`|< object > array|
|**user_participating**  <br>*required*|Identifies user's participation in the event  <br>**Example** : `false`|boolean|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-profile-get"></a>
<details><summary><h3>Endpoint to view profile of current user</h3></summary>

```HTTP
GET /api/profile/
```


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|User is successfully fetched.|[Response 200](#api-profile-get-response-200)|
|**404**|There is no user with the same id as token.|No Content|

<a name="api-profile-get-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**email**  <br>*required*|Email of user  <br>**Example** : `"user@email.com"`|string|
|**first_name**  <br>*required*|First name of user  <br>**Example** : `"Ali"`|string|
|**id**  <br>*required*|Id of user  <br>**Example** : `3`|integer|
|**is_verified**  <br>*required*|True if user is verified  <br>**Example** : `true`|boolean|
|**last_name**  <br>*required*|Last name of user  <br>**Example** : `"Yılmaz"`|string|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-search-get"></a>
<details><summary><h3>Endpoint to fetch all events and art items on the platform</h3></summary>

```HTTP
GET /api/search
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**query**  <br>*optional*|A keyword with which the content on the platform is filtered.|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Event and Art Item information succesfuly retrieved.|[Response 200](#api-search-get-response-200)|

<a name="api-search-get-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**art_items**  <br>*required*|List of art item data|< [art_items](#api-search-get-art_items) > array|
|**events**  <br>*required*|List of event data|< [events](#api-search-get-events) > array|

<a name="api-search-get-art_items"></a>
**art_items**

|Name|Description|Schema|
|---|---|---|
|**content_uri**  <br>*optional*|The link to the resource file of the art item (image, gif, etc.)  <br>**Example** : `"https://en.wikipedia.org/wiki/The_Starry_Night#/media/File:Van_Gogh_-_Starry_Night_-_Google_Art_Project.jpg"`|string|
|**creation_date**  <br>*optional*|The date when the art item is created  <br>**Example** : `"2022-05-17"`|string|
|**creator_artist**  <br>*optional*|User ID of the creator of the art item  <br>**Example** : `29`|integer|
|**description**  <br>*optional*|The informative text about the art item  <br>**Example** : `"The Starry Night is an oil-on-canvas painting by the Dutch Post-Impressionist painter Vincent van Gogh."`|string|
|**id**  <br>*optional*|ID of the art item  <br>**Example** : `37`|integer|
|**name**  <br>*optional*|Name of the art item  <br>**Example** : `"The Starry Night"`|string|

<a name="api-search-get-events"></a>
**events**

|Name|Description|Schema|
|---|---|---|
|**artist_id**  <br>*optional*|ID of the creator artist  <br>**Example** : `2`|integer|
|**city**  <br>*optional*|City where the event takes place  <br>**Example** : `"Istanbul"`|string|
|**date**  <br>*optional*|Date of the event  <br>**Example** : `"Fri, 01 Apr 2022 00:00:00 GMT"`|string|
|**description**  <br>*optional*|The informative text about the event  <br>**Example** : `"An event to feel as if you are cruising in the ocean without setting foot on a boat."`|string|
|**id**  <br>*optional*|Id of the event  <br>**Example** : `3`|integer|
|**poster_link**  <br>*optional*|Link to the event poster  <br>**Example** : `"https://en.wikipedia.org/wiki/Ivan_Aivazovsky#/media/File:Aivazovsky_-_Self-portrait_1874.jpg"`|string|
|**title**  <br>*optional*|Title of the event.  <br>**Example** : `"The Aivazovsky Day"`|string|

</details>

<a name="api-signup-post"></a>
<details><summary><h3>Endpoint to sign up</h3></summary>

```HTTP
POST /api/signup
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**email**  <br>*required*|Email of the new user|string|
|**Body**|**first_name**  <br>*required*|First name of the new user|string|
|**Body**|**is_artist**  <br>*required*|States whether the new user is an artist|string|
|**Body**|**last_name**  <br>*required*|Last name of the new user|string|
|**Body**|**password**  <br>*required*|Password of the new user|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|The sign up was successful, a new user has been created.|[Response 201](#api-signup-post-response-201)|
|**409**|A user with the specified email already exists.|No Content|

<a name="api-signup-post-response-201"></a>
**Response 201**

|Name|Description|Schema|
|---|---|---|
|**access_token**  <br>*required*|An access token for the newly created user to access restricted content  <br>**Example** : `"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJodHRwczovL2V4YW1wbGUuYXV0aDAuY29tLyIsImF1ZCI6Imh0dHBzOi8vYXBpLmV4YW1wbGUuY29tL2NhbGFuZGFyL3YxLyIsInN1YiI6InVzcl8xMjMiLCJpYXQiOjE0NTg3ODU3OTYsImV4cCI6MTQ1ODg3MjE5Nn0.CA7eaHjIHz5NxeIJoFK9krqaeZrPLwmMmgI_XiQiIkQ"`|string|

</details>

<a name="api-verification-request-post"></a>
<details><summary><h3>Endpoint to create a verification request</h3></summary>

```HTTP
POST /api/verification/request
```


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|A verification request data is successfully created.|[Response 201](#api-verification-request-post-response-201)|
|**409**|There is a request, whose status is 'Pending', for the user requesting verification. (OR) The user requesting verification is already verified.|No Content|
|**500**|Server Error.|No Content|

<a name="api-verification-request-post-response-201"></a>
**Response 201**

|Name|Description|Schema|
|---|---|---|
|**id**  <br>*required*|ID of the newly created request  <br>**Example** : `14`|integer|


#### Security

|Type|Name|
|---|---|
|**apiKey**|**[BearerAuth](#bearerauth)**|

</details>

<a name="api-verification-review-request_id-post"></a>
<details><summary><h3>Endpoint to review a verification request</h3></summary>

```HTTP
POST /api/verification/review/{request_id}
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**result**  <br>*required*|The decision for the verification request|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|The decision for the request is processed succesfully.|[Response 201](#api-verification-review-request_id-post-response-201)|
|**404**|There is no available request with the given id|No Content|
|**500**|Server error.|No Content|

<a name="api-verification-review-request_id-post-response-201"></a>
**Response 201**

|Name|Description|Schema|
|---|---|---|
|**id**  <br>*required*|ID of the processed request  <br>**Example** : `37`|integer|
|**status**  <br>*required*|Status of the request  <br>**Example** : `1`|integer|

</details>

<a name="api-verification-request_id-get"></a>
<details><summary><h3>Endpoint to fetch a verification request with a given ID</h3></summary>

```HTTP
GET /api/verification/{request_id}
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**request_id**  <br>*required*|ID of the verification request|integer|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|Verification request with the given ID is successfully fetched.|[Response 201](#api-verification-request_id-get-response-201)|
|**404**|There is no verification request with the given ID.|No Content|

<a name="api-verification-request_id-get-response-201"></a>
**Response 201**

|Name|Description|Schema|
|---|---|---|
|**historical_event**  <br>*required*|A historical event that happened on the day the user requested verification  <br>**Example** : `"Ashina Jiesheshuai of the Eastern Turkic Khaganate failed in an attempt to assassinate Emperor Taizong of the Chinese Tang dynasty and was killed by pursuers."`|string|
|**id**  <br>*required*|ID of the verification request  <br>**Example** : `9`|integer|
|**request_date**  <br>*required*|The date the user has requested verification, in Epoch format  <br>**Example** : `"2022-05-19 19:50:10.936008"`|string|
|**status**  <br>*required*|Status of the request. Status is 0 when a request is created, 1 if the request is accepted and -1 if the request is rejected  <br>**Example** : `"Rejected"`|string|
|**user_id**  <br>*required*|ID of the user requested verification  <br>**Example** : `4`|integer|
|**year**  <br>*required*|In what year the historical event happened?  <br>**Example** : `630`|integer|

</details>

<a name="api-wikipedia_definition-post"></a>
<details><summary><h3>Endpoint to get a definition of a word from wikipedia</h3></summary>

```HTTP
POST /api/wikipedia_definition
```


#### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**word**  <br>*required*|Word to be searched on wikipedia|string|


#### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Got a definition from wikipedia successfully|[Response 200](#api-wikipedia_definition-post-response-200)|
|**400**|Did not send any words.|No Content|

<a name="api-wikipedia_definition-post-response-200"></a>
**Response 200**

|Name|Description|Schema|
|---|---|---|
|**definition**  <br>*required*|Definition of the word in query.  <br>**Example** : `"Pizza (Italian: [ˈpittsa], Neapolitan: [ˈpittsə]) is a dish of Italian origin consisting of a usually round, flat base of leavened wheat-based dough topped with ..."`|string|

</details>




<a name="securityscheme"></a>
## Security

<a name="bearerauth"></a>
### BearerAuth
*Type* : apiKey  
*Name* : Authorization  
*In* : HEADER



