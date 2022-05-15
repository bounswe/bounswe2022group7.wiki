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

<details><summary><h2>View Participants For a event</h2></summary>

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

- **Endpoint address**: `/api/participants/add`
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

- **Endpoint address**: `/api/participants/remove`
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
</details>

