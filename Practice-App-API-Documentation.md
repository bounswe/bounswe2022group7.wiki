<details>
<summary><h1>Template (API Functionality Category)</h1></summary>

Summary of the category
<details><summary><h2>Functionality</h2></summary>

Description

- **Endpoint address**: `/api/<your_endpoint>`
- **Authorization:** Required/Not-required

***

<h3> Request </h3>

- **Request Type:** GET/POST/PUT

- <h4>Request Header</h4>
   
   ```HTTP Header
   HEADER INFO
   ```
- <h4>Request Parameters:</h4> 

  - **PARAMETER**
    - **Description:** Sample desc.
    - **Type:** Type of Parameter

- <h4>Request Body:</h4>

   - **Type:** JSON/FormData/Argument
    ```JSON
    Request BODY
    ```

***
<h3> Response </h3>

<h4> Response Status </h4>

- '200' (SUCCESS):

   - **Response Header**:
     ```
       Response Header
     ```
   - **Response Body**:
     - **Type**: JSON, etc.

     ```JSON
     Response Body
     ```
- 'Default' (ERROR):

   - **Response Header**:
     ```
       Response Header
     ```
   - **Response Body**:
     - **Type**: JSON, etc.
     ```JSON
     Response Body
     ```

</details>
</details>

<details>
<summary><h1>Events</h1></summary>

The user can create, edit, view and participate in events. This category handles these features.

<details><summary><h2>View Participants</h2></summary>

With an event_id given as a query parameter, this endpoint lists all participants for the event with given "event_id"

- **Endpoint address**: `/api/participants`
- **Authorization:** Not-required

***

<h3> Request </h3>

- **Request Type:** GET

- <h4>Request Parameters:</h4> 

   - **event_id**
      - **Description:** ID of the event you want to see the participants of 
      - **Type:** integer
 

***
<h3> Response </h3>

<h4> Response Status </h4>

- '200' (SUCCESS):
   - **Response Type:** JSON
   - **Response Body**: Will return an array named **"participants"** filled with objects with **"user_id"**

     ```JSON
     {
         "participants": [
             { "user_id": 1 },
             { "user_id": 2 },
             { "user_id": 3 }
         ]
     }
     ```

- Default (ERROR):

   - **Response Body**:
      - **Response Type:** JSON
        ```JSON
        {        
          "error" : "error message"
        }
        ```

</details>
<details><summary><h2>Add Participant(s) to an Event</h2></summary>

Adds participant(s) to the event with given ID.

- **Endpoint address**: `/api/participants`
- **Authorization:** Required

***

<h3> Request </h3>

- **Request Type:** POST
- <h4>Request Header</h4>

   - **TOKEN_STRING**: Auth token returned after login
     ```HTTP Header
     Authorization: Bearer TOKEN_STRING
     ```



- <h4>Request Body:</h4>

   - **Description:** A JSON file with "event_id" for target event, and a "participants" array of objects consisting of "user_id" 
   - **Type:** JSON

     ```JSON
     {
         "event_id": 1,
         "participants": [
             {
                 "user_id": 1
             }
         ]
     }
     ```

 

***
<h3> Response </h3>

<h4> Response Status </h4>

- '201' (SUCCESS):
   - **Response Body**: Will return a success message
        - **Response Type:** JSON

        ```JSON
        {        
          "success" : "Successfully added to event."
        }
        ```

- '4xx-5xx' (ERROR):
   - **Response Body**:
        - **Response Type:** JSON
        
        ```JSON
        {        
          "error" : "error message"
        }
        ```

</details>
<details><summary><h2>Remove Participant(s) from an Event</h2></summary>

Removes participant(s) from the event with given ID.

- **Endpoint address**: `/api/participants`
- **Authorization:** Required

***

<h3> Request </h3>

- **Request Type:** DELETE
- <h4>Request Header</h4>

   - **TOKEN_STRING**: Auth token returned after login
     ```HTTP Header
     Authorization: Bearer TOKEN_STRING
     ```



- <h4>Request Body:</h4>

   - **Description:** A JSON file with "event_id" for target event, and a "participants" array of objects consisting of "user_id" 
   - **Type:** JSON

     ```JSON
     {
         "event_id": 1,
         "participants": [
             {
                 "user_id": 1
             }
         ]
     }
     ```

 

***
<h3> Response </h3>

<h4> Response Status </h4>

- '200' (SUCCESS):
   - **Response Body**: Will return a success message
        - **Response Type:** JSON

        ```JSON
        {        
          "success" : "Successfully removed the participant"
        }
        ```

- '4xx-5xx' (ERROR):
   - **Response Body**:
        - **Response Type:** JSON
        
        ```JSON
        {        
          "error" : "error message"
        }
        ```

</details>

<details><summary><h2>Create Event</h2></summary>

Create a new physical event on the platform as an artist.

- **Endpoint address**: `/api/event`
- **Authorization:** Required

***

<h3> Request </h3>

- **Request Type:** POST

- <h4>Request Header</h4>

   - **TOKEN_STRING**: Auth token returned after login/signup
     ```HTTP Header
     Authorization: Bearer TOKEN_STRING
     ```

- <h4>Request Body:</h4>

   - **Description:** A JSON file that contains the information required to create the event
   - **Type:** JSON

     ```JSON
     {
         "title": "Bismarck Day",
         "description": "Day where we celebrate Bismarck",
         "poster_link": "https://upload.wikimedia.org/wikipedia/commons/9/92/Bundesarchiv_Bild_146-2005-0057%2C_Otto_von_Bismarck_%28cropped%29.jpg",
         "date": "2022-04-01",
         "city": "Berlin"
     }
     ```

***
<h3> Response </h3>

<h4> Response Status </h4>

- '201' (CREATED):

   - **Response Body**: A JSON that contains the id of the new event is returned
     - **Type**: JSON

     ```JSON
     {
         "id":2
     }
     ```

- '400' (BAD REQUEST):

   - **Response Body**: If the "date" value in the request JSON is not in the correct format, an error is returned. 
     - **Type**: JSON

     ```JSON
     {
         "error": "Date you have entered is not valid. Format is \"%Y-%m-%d\". You entered \"<DATE>\"."
     }
     ```

- '400' (BAD REQUEST):

   - **Response Body**: If the request doesn't contain all of the necessary fields, an error is returned.
     - **Type**: JSON

     ```JSON
     {
         "error": "You have not provided some of the required fields. You are missing: <MISSING FIELDS>"
     }
     ```

- '409' (CONFLICT):

   - **Response Body**: If the event title in the request body already exists on the platform, an error is returned.
     - **Type**: JSON

     ```JSON
     {
         "error": "Please enter a title that doesn't exist in the platform."
     }
     ```

</details>

<details><summary><h2>View Event</h2></summary>

Get the data of an event on the platform. Contains an external API reference.

- **Endpoint address**: `/api/search/<event_id>`
- **Authorization:** Not-required

***

<h3> Request </h3>

- **Request Type:** GET

***
<h3> Response </h3>

<h4> Response Status </h4>

- '200' (SUCCESS):

   - **Response Body**:
     - **Type**: JSON

     ```JSON
     {
         "artist_id":3,
         "artist_name":"Otto von Bismarck",
         "city":"Berlin",
         "date":"Fri, 01 Apr 2022 00:00:00 GMT",
         "description":"Day where we celebrate Bismarck",
         "id":2,
         "poster_link":"https://upload.wikimedia.org/wikipedia/commons/9/92/ Bundesarchiv_Bild_146-2005-0057%2C_Otto_von_Bismarck_%28cropped%29.jpg",
         "title":"Bismarck Day",
         "weather":{
             "temp":"13.17 C",
             "weather":"Rain"
         }
     }
     ```

- '404' (NOT FOUND):

   - **Response Body**:
     - **Type**: JSON

     ```JSON
     {
         "error": "There are no events with the id <EVENT_ID>."
     }
     ```

</details>

</details>

<details>
<summary><h1>Home & Search</h1></summary>

The user can view content on the platform. User can use a keyword to filter the content on the platform. This category handles these features.

<details><summary><h2>View Content</h2></summary>

Description

- **Endpoint address**: `/api/search`
- **Authorization:** Not-required

***

<h3> Request </h3>

- **Request Type:** GET


- <h4>Request Parameters:</h4> 

  - **query**
    - **Description:** Optional. Used as a keyword when filtering the content if provided
    - **Type:** string

***
<h3> Response </h3>

<h4> Response Status </h4>

- '200' (SUCCESS):

   - **Response Body**:
     - **Type**: JSON

     ```JSON
     {
        "art_items":[
        ],
        "events":[
            {
                "artist_id":3,
                "city":"Berlin",
                "date":"Fri, 01 Apr 2022 00:00:00 GMT",
                "description":"Day where we celebrate Bismarck",
                "id":2,
                "poster_link":"https://upload.wikimedia.org/wikipedia/commons/9/92/ Bundesarchiv_Bild_146-2005-0057%2C_Otto_von_Bismarck_%28cropped%29.jpg",
                "title":"Bismarck Day"
            },
            {
                "artist_id":2,
                "city":"Istanbul",
                "date":"Fri, 29 Jul 2022 00:00:00 GMT",
                "description":"Day where we celebrate Aivazovsky",
                "id":1,
                "poster_link":"https://upload.wikimedia.org/wikipedia/commons/c/c6/Aivazovsky_-_Self-portrait_1874. jpg",
                "title":"Aivazovsky Day"
            }
        ]
     }
     ```

</details>
</details>

<details>
<summary><h1>Copyright Infringement Report</h1></summary>

<details>
<summary><h2>Create Copyright Report</h2></summary>
Documentation for reporting a copyright infringement:
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169283064-6899bbc5-d981-4bad-8b86-914a510fd48e.png">
</details>

<details>
<summary><h2>View Copyright Report</h2></summary>
 Documentation for viewing the reports:
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169283203-c3d6884a-cdf9-4b0f-a5f5-1e49c5d97123.png">
</details>

<details>
<summary><h2>Remove Reported Art Item</h2></summary>
Documentation for deleting the reported art item:
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169289524-7200e63f-288f-486f-b68f-5d74ebfb4111.png">
</details>
</details>

<details>
<summary><h1>Discussion Forum Post Comments</h1></summary>

<details>
<summary><h2>Create Post Comments</h2></summary>
Documentation for creating a post comment:
<img width="1250" src="https://user-images.githubusercontent.com/60221908/169420297-6bd6a956-4818-499c-9e20-9e13bd96e44f.png">

</details>

<details>
<summary><h2>View Discussion Forum Post with Comments</h2></summary>
 Documentation for viewing the discussion forum post with comments:
<img width="1250" src="https://user-images.githubusercontent.com/60221908/169420354-b7280c54-1676-46d0-85a3-ec085f304748.png">

</details>

</details>

<details>
<summary><h1>Wikipedia Search</h1></summary>

<details><summary><h2>Search Wikipedia</h2></summary>

Returns definiton of a given word from wikipedia.

- **Endpoint address**: `/api/wikipedia_definition`
- **Authorization:** Not-required

***

<h3> Request </h3>

- **Request Type:** POST

- <h4>Request Body:</h4>

   - **Description:** A JSON file with "word" for word to be searched for.
   - **Type:** JSON

     ```JSON
     {
         "word": "a"
     }
     ```

***
<h3> Response </h3>

<h4> Response Status </h4>

- '200' (SUCCESS):

   - **Response Body**:
     - **Type**: JSON

     ```JSON
     {
        "definition": "A, or a, is the first letter and the first vowel of the modern English alphabet and the ISO basic Latin alphabet."
     }
     ```

</details>
</details>

<details>
<summary><h1>View Profile</h1></summary>

<details><summary><h2>Profile</h2></summary>

Returns profile information of the user if user is logged in.

- **Endpoint address**: `/api/profile`
- **Authorization:** Required

***

<h3> Request </h3>

- **Request Type:** GET

- <h4>Request Header</h4>

   - **TOKEN_STRING**: Auth token returned after login
     ```HTTP Header
     Authorization: Bearer TOKEN_STRING
     ```

***
<h3> Response </h3>

<h4> Response Status </h4>

- '200' (SUCCESS):

   - **Response Body**:
     - **Type**: JSON

     ```JSON
     {
        "email": "ali@yılmaz.boun.edu.tr"
        "first_name": "Ali"
        "last_name": "Yılmaz"
        "is_verified": true
        "id": 2
     }
     ```

</details>
</details>
