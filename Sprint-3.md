### 1. ECn Strategies:

Ambrosiana checks for current internet state. During this time, the book views store the images locally and the UI states in order to remember data in the off chance the device goes offline. Authentication is strictly network reliant so it cannot be thought for ECn. As for the rest, state can be saved locally for every screen, ensuring no loss on data and allowing network operations complete in a further time where net is available.

### 2. Business questions:

When is the app more active?
![image](https://github.com/user-attachments/assets/336c8c43-2191-48a1-94bf-9423914f97db)

How many new users are we getting per day?
![image](https://github.com/user-attachments/assets/42081665-cb87-49eb-9491-589c3d2c914f)


### 3. Multithreading:

Every call to the backend is being handled asynchronously using AWS Amplify Coroutine support for Kotlin. Making the entire backend natively supported for coroutines for data fetching, file handling and data creation.

![image](https://github.com/user-attachments/assets/aef223c9-dfe9-440d-8669-c1b46ac89ff7)

In this case, book fetching and analytics are being called from a child process, living in the viewModelScope, and as such, does not block the UI.

As well as handling backend processes, concurrency is implemented for IO as well for image handling.
![image](https://github.com/user-attachments/assets/e98f7bd6-9edd-40ff-8bb5-fd0e55cbf797)

In this case, local image fetching is done on a separate thread using the IO Dispatcher Android provides for IO operations.

### 4. Local storage:

Currently every book thumbnail is being stored locally upon download from AWS S3. Using an LRU Cache strategy we keep the most viewed thumbnails in and scrap the rest.
![image](https://github.com/user-attachments/assets/cbf5c052-299c-4d7e-b20e-c497f198f929)


### 5. ECn Implementation:

![image](https://github.com/user-attachments/assets/697b99a4-01ba-4f5a-845f-a223fe68b188)

This function handles on load interaction of one of the screens. If initial network connection is not available, a friendly error is shown. This is the same for every page.
Upon loading, in connection is lost, the state is collected and retried again when network is available.


### 6. Caching Strategies and Context-Aware features:

LRU Caching is used to keep the most used images in the application. These can be later retrieved again from S3 if needed.

Aside from local cache, the entire GraphQL database has a small, distributed network cache provided by AWS.
![image](https://github.com/user-attachments/assets/9ce6138a-077a-45f9-b0bf-7e123253580a)

This caches are located throughout several availability zones. Users are assigned a zone based on their location data provided by AWS's Amazon Location Services plugin for Kotlin.

![image](https://github.com/user-attachments/assets/f2164e77-681f-44ed-815b-a02cee8eec79)






