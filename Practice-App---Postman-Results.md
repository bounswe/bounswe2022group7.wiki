This page contains the usage of our practice app API endpoints with Postman.

<details>
<summary><strong>Feature Template (Author)</strong></summary>

Image 1

Image 2

</details>

<details>
<summary><strong>Create Art Item (Can Atakan Uğur)</strong></summary>

### `POST` requests to `/api/art_item`

* Success, status code: 201

<img width="1354" alt="Screen Shot 2022-05-18 at 16 48 20" src="https://user-images.githubusercontent.com/56476673/169058327-4da3ac5b-9194-441d-b714-2d0ab1fd9d90.png">

* Error, status code: 400
<img width="1354" alt="Screen Shot 2022-05-18 at 16 47 56" src="https://user-images.githubusercontent.com/56476673/169058557-9b4eaee1-6f6e-4c4f-927e-5c1007eff960.png">

* Error, status code: 409 (trying to create same art item again)
<img width="1354" alt="Screen Shot 2022-05-18 at 16 49 01" src="https://user-images.githubusercontent.com/56476673/169058648-dc16c357-a2f1-4192-b08a-fc1a17576483.png">

</details>

<details>
<summary><strong>View Art Item (Can Atakan Uğur)</strong></summary>

### `GET` requests to `/api/art_item/<art_item_id>`

* Success, status code: 200
<img width="1354" alt="Screen Shot 2022-05-18 at 16 18 34" src="https://user-images.githubusercontent.com/56476673/169056821-d9a6d445-e53b-467b-b4ef-3f4b863eaaf7.png">

* Error, status code: 404
<img width="1354" alt="Screen Shot 2022-05-18 at 16 22 12" src="https://user-images.githubusercontent.com/56476673/169057933-60890348-cd65-4de5-9cdc-dd6502086736.png">

</details>

<details>
<summary><strong>Create Event (Cahid Arda Öz)</strong></summary>

![image](https://user-images.githubusercontent.com/57228345/169150914-5feff59d-e7a6-4c65-8ce5-327f0d1f460b.png)


</details>

<details>
<summary><strong>View Event (Cahid Arda Öz)</strong></summary>

![image](https://user-images.githubusercontent.com/57228345/169151249-4076c362-3381-4f85-b70e-2dadb481cb1b.png)


</details>

<details>
<summary><strong>View Event Participants (Erim Erkin Doğan)</strong></summary>

<img width="1250" alt="resim" src="https://user-images.githubusercontent.com/26660856/169353837-1ca0651d-b81e-4571-b13a-4190d4a0eee5.png">



</details>

<details>
<summary><strong>Get Share Link For Event (Erim Erkin Doğan)</strong></summary>

<img width="1250" alt="resim" src="https://user-images.githubusercontent.com/26660856/169353734-85c99d11-9cce-4a45-a197-4306ec30d371.png">




</details>

<details>
<summary><strong>Add Participant to Event (Erim Erkin Doğan)</strong></summary>

<img width="1250" alt="resim" src="https://user-images.githubusercontent.com/26660856/169354016-65049f3e-77ae-4b00-998d-b9c6a925cc50.png">

</details>

<details>
<summary><strong>Remove Participant from Event (Erim Erkin Doğan)</strong></summary>

<img width="1250" alt="resim" src="https://user-images.githubusercontent.com/26660856/169353280-72b5cadc-88ab-4175-9933-48a6e08e9ceb.png">

</details>


<details>
<summary><strong>Create Copyright Report (Ali Can Milani)</strong></summary>

## `POST` requests to `/api/copyright`

### Success, status code: 201
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169287428-3ede36b0-7b8d-4767-bbfe-3b4bae403c94.png">

### Error, status code: 400
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169287644-87a359a1-030c-4997-b8eb-c4d4a80aab04.png">

### Error, status code: 404
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169287733-c3dc9d40-08e9-4433-9c33-71cdeb798018.png">

</details>

<details>
<summary><strong>View Copyright Report (Ali Can Milani)</strong></summary>

## `GET` requests to `/api/copyright/<report_id>`

### Success, status code: 200
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169288220-5d1b0094-e82f-4231-80c4-840187720351.png">

### Error, status code: 404
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169288350-9d965bee-d82d-4e18-9ad4-65e98619048d.png">

</details>

<details>
<summary><strong>Remove Reported Art Item (Ali Can Milani)</strong></summary>

## `DELETE` requests to `/api/copyright`

### Success, status code: 200
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169289174-a74937d0-8256-4026-a39d-78205fc34778.png">

### Error, status code: 400
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169289276-dd13ee40-070c-45b3-b9da-32f9b04b59b0.png">

### Error, status code: 404
<img width="1250" src="https://user-images.githubusercontent.com/47609112/169289351-59b68a42-76bd-494e-a47d-9a681a930c77.png">

</details>


<details>
<summary><strong>Home (Cahid Arda Öz)</strong></summary>

![image](https://user-images.githubusercontent.com/57228345/169150947-828e6203-008a-4e55-afaf-4328d0d72ea0.png)

</details>

<details>
<summary><strong>Wikipedia Search (Atilla Türkmen)</strong></summary>

![168970877-7b6e266a-44db-4d9e-bd91-9688beeff538](https://user-images.githubusercontent.com/59166549/169363365-be478a07-3933-4767-8950-257b2cbc506c.png)

</details>

<details>
<summary><strong>View Profile (Atilla Türkmen)</strong></summary>

![168999213-3b0952e3-370e-4e22-ba8a-53ffee3eb291](https://user-images.githubusercontent.com/59166549/169363650-0e7dae0d-36fa-4f5d-9c8e-aa560d7527d6.png)

</details>

<details>
<summary><strong>Create Comment under the Discussion Forum Post(Aziza Mankenova)</strong></summary>

### `POST` requests to `/api/forum_comment_post`

* Success, status code: 201

![image](https://user-images.githubusercontent.com/60221908/169414013-3b8d0973-a52b-4ac7-ab98-e8af8175a392.png)

* Error, status code: 400

![image](https://user-images.githubusercontent.com/60221908/169414029-6a846be0-677b-4e16-9d49-99b79f03efc5.png)

* Error, status code: 401 (unauthorized)

![image](https://user-images.githubusercontent.com/60221908/169414054-1ed51733-52b6-4d85-ac81-706cc80c2320.png)

</details>

<details>
<summary><strong>View Forum Post with comments(Aziza Mankenova)</strong></summary>

### `GET` requests to `/api/get_discussion_post/<post_id>`

* Success, status code: 200

![image](https://user-images.githubusercontent.com/60221908/169548303-13880fd7-50ef-48e1-8fb7-4447f75921f8.png)
![image](https://user-images.githubusercontent.com/60221908/169548321-e89b80f7-7165-48d4-967b-a27ae3e91099.png)


* Error, status code: 404

![image](https://user-images.githubusercontent.com/60221908/169548367-d9347956-0107-4d93-8ebe-6ddeaf900cb4.png)

</details>


<details>
<summary><strong>Request Verification (Musa Şimşek)</strong></summary>

### `POST` requests to `/api/verification/request`

# Success, status code: 201
![Screenshot (8)](https://user-images.githubusercontent.com/74203551/169505557-e5715e1d-b543-478a-ac99-1af39657c7a2.png)

# Error, status code: 409 (There is a pending request)
![Screenshot (9)](https://user-images.githubusercontent.com/74203551/169506388-0b6ce63c-d620-4c89-a344-ea14c14cefdd.png)

# Error, status code: 409 (The user is already verified)
![Screenshot (15)](https://user-images.githubusercontent.com/74203551/169506566-13eb4463-e165-480e-b083-ce73badb7182.png)

</details>


<details>
<summary><strong>View Verification Request (Musa Şimşek)</strong></summary>

### `GET` requests to `/api/verification/<request_id>`

# Success, status code: 201
![Screenshot (10)](https://user-images.githubusercontent.com/74203551/169507326-e5a375f7-d055-4203-97a5-bebeb4379cd0.png)

# Error, status code: 404 (No request with this id is available)
![Screenshot (17)](https://user-images.githubusercontent.com/74203551/169507394-99173a81-bbfe-4c34-8e9d-d5304c96676a.png)

</details>


<details>
<summary><strong>Review Verification Request (Musa Şimşek)</strong></summary>

### `POST` requests to `/api/verification/review/<request_id>`

# Success, status code: 201
![Screenshot (14)](https://user-images.githubusercontent.com/74203551/169507655-07092576-f5db-4562-aec7-c50d21e0fde3.png)

# Error, status code: 404(No request with this id is available)
![Screenshot (18)](https://user-images.githubusercontent.com/74203551/169508211-f056d190-a59f-41c9-8789-025eb3bdf4c0.png)

</details>
