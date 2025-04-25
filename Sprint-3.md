# Sprint 3 - Final Report

In this sprint, we continued developing our mobile application, incorporating advanced features such as eventual connectivity strategies, multithreading, local storage, and caching. Below are the required components for the deliverable.


---

## Business Questions Implemented

### Type 1 – App's Telemetry
* How long does the app stay in the background before users reopen it?
* What percentage of API requests result in timeouts or failed responses?

### Type 2 - Direct user experience improvement
* How many users have posted a favor request but have not received any responses in the last 24 hours?
* What days and times show the highest request and response activity, allowing us to suggest the best times to post?
* What is the acceptance rate of requests based on the offered reward, to recommend optimal amounts?

### Type 3 - Features analysis
* Which app features have a usage rate below 5% of weekly active users, suggesting possible improvements or removal?

---

## Eventual Connectivity Strategy

### Network Falling Back to Cache

For both kotlin and flutter we adopted the Network Falling Back to Cache strategy as our eventual connectivity solution. This approach ensures that users always see relevant content, even when there is no internet connection. When the app is opened with an active connection, it fetches the latest 50 favor requests from Supabase, displays them to the user, and stores them locally using Hive or SQLite. If the app is opened without connectivity, or if the request to Supabase fails due to a network error or server issue, the app automatically loads and displays the most recently cached favor data. This ensures continuity of experience, allowing users to browse favor requests even in offline environments. Additionally, if the connection is lost while browsing or submitting a favor, the app queues the actions locally and retries them once the connection is restored, notifying the user that the operation will be completed later. This strategy was chosen to provide a robust user experience that prioritizes real-time data when available but guarantees functionality during offline scenarios. It aligns with our application's goals of responsiveness, reliability, and user trust.

---

## Local Storage Strategy

### Hive (Flutter)
For flutter we implemented a local storage strategy using Hive, a lightweight NoSQL database designed for efficient local persistence of structured data such as JSON. Hive allows us to store and retrieve the most recent favor requests quickly and without complex setup. This approach provides a fast and reliable way to maintain essential data across sessions, ensuring that users can access previously loaded content even when the app is offline. Hive was chosen over alternatives like SQLite or SharedPreferences due to its simplicity, performance, and native support for storing lists of objects, making it an ideal solution for our caching needs.

### Local Persistence with Room and DataStore (Kotlin)
In our Kotlin module we’ll persist recent favours in a lightweight on device database by using Jetpack’s Room ORM: each favour is stored as a simple entity with its JSON payload and a syncedAt timestamp, and we expose a Flow<List<FavourEntity>> so the UI always reads the latest snapshot without blocking the main thread. For very small helper data we’ll lean on Proto DataStore schema driven ideal for key value pairs so we don’t overburden Room with trivial records. This combination gives us a pure Kotlin, Jetpack first solution that keeps essential data across sessions, survives process death, and ensures offline resilience without the complexity of manual file I/O or custom serializers.

---

## Multithreading/Concurrency Strategy

### Future & Isolate (Flutter)
We implemented a multithreading strategy using Futures and Isolates, native to the Flutter framework. We use Futures to manage asynchronous operations such as network requests to Supabase and local caching with Hive, ensuring the main UI thread remains unblocked. Additionally, we use an Isolate specifically during the process of extracting and processing all the favor requests. This operation involves parsing potentially large amounts of data, which could impact the performance of the app if executed on the main thread. By offloading this task to an isolate, we ensure that the data processing happens in parallel without affecting the user experience. This implementation fulfills the requirement of applying at least one multithreading/concurrency strategy in our app and enhances the app's ability to handle large datasets efficiently.

### Concurrency with Coroutines & WorkManager (Kotlin)
We’ll adopt a coroutine based model where all non UI work, such as network calls, data storage or heavier data processing, runs off the main thread on appropriate background dispatchers. The UI thread remains entirely free for rendering. Any longer lived synchronization or cleanup tasks are handed off to our background work framework which manages retries and system constraints. This approach keeps the user interface smooth, simplifies our concurrency code, and relies solely on Kotlin’s native tooling rather than platform specific hacks.

---

## Caching Strategy

### Hive (Flutter)
To support offline access and improve load performance, we implemented a persistent caching strategy using the local storage setup provided by Hive. By leveraging Hive's lightweight, high-speed NoSQL database, we are able to cache favor request data directly on the device, ensuring it persists across sessions. This allows users to access previously fetched content even without an internet connection. Our caching layer is tightly integrated with the app’s data flow, enabling quick reads and writes while maintaining data integrity. This persistent caching strategy enhances the user experience by reducing loading times and providing a reliable fallback when network access is unavailable, all without the complexity of more traditional database solutions.

### LRU (Kotlin)
We’ll implement a simple in memory LRU cache (using Androids LruCache<K, V>) to store each user last‐known location and the exact timestamp when the app was last used. On any screen or background operation that needs geo-data, we first consult this cache, if the entry exists (and isn’t older than our chosen freshness window, 30 seconds), we instantly retrieve its Location object and associated LocalDateTime in O(1) time and update the UI without invoking the location services or hitting the network; if it’s missing or stale, we launch a coroutine to fetch fresh coordinates, insert the new (location, timestamp) pair into the LRU cache, and then notify observers. Because LruCache automatically evicts the least recently used entries under memory pressure, we get good performance and negligible risk of leaks or manual cleanup because all is within pure Kotlin and Jetpack libraries.

---

## Ethics and Best Practices

---
