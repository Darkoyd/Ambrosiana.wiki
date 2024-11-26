### 1. ECn Strategies:

Ambrosiana checks for current internet state. During this time, the book views store the images locally and the UI states in order to remember data in the off chance the device goes offline. Authentication is strictly network reliant so it cannot be thought for ECn. As for the rest, state can be saved locally for every screen, ensuring no loss on data and allowing network operations complete in a further time where net is available.

### 2. Business questions:

### 3. Multithreading:

Every call to the backend is being handled asynchronously using AWS Amplify Coroutine support for Kotlin. Making the entire backend natively supported for coroutines for data fetching, file handling and data creation.

### 4. Local storage:

Currently every book thumbnail is being stored locally upon download from AWS S3. Using an LRU Cache strategy we keep the most viewed thumbnails in and scrap the rest.

5. ECn Implementation:

6. Caching Strategies:

LRU Caching is used to keep the most used images in the application. These can be later retrieved again from S3 if needed.

