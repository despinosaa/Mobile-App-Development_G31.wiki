# Sprint 3 - Final Report

In this sprint, we continued developing our mobile application, incorporating advanced features such as eventual connectivity strategies, multithreading, local storage, and caching. Below are the required components for the deliverable.

---

## Features

- List all pending favors
- Sort favors by category
- Sort favors by publish time (ascending or descending)
- Sort favors using the smart feature
- Log in with Microsoft authentication
- Accept a favor
- Publish a favor
- View accepted favors
- View requested favors
- View profile data
- Update mobile number
- View profile reviews
- Log out

---

## Business Questions Implemented

### Type 1 – App's Telemetry
* What is the average response time of each screen?
* What is the average response time of the app through time?

### Type 2 - Direct user experience improvement
* How many users have posted a favor request but have not received any responses in the last 24 hours?
* What days and times show the highest request and response activity, allowing us to suggest the best times to post?
* What is the acceptance rate of requests based on the offered reward, to recommend optimal amounts?

### Type 3 - Features analysis
* Which app features have a usage rate below 5% of weekly active users, suggesting possible improvements or removal?

---

## Eventual Connectivity Strategy

### Kotlin

Our “Eventual Connectivity Strategy” uses a single NetworkChecker utility to probe Android’s ConnectivityManager and determine whether the device has both Internet and validated network capabilities. Each screen performs this check as soon as it enters composition, updating an isOnline state that drives the UI: on the CreateFavorScreen, we immediately present a blocking AlertDialog (“Estás sin conexión”) that routes users back to Home if they’re offline, while on the Home and History screens we render a centered message informing the user of their disconnected status. By gating all network-dependent actions on this flag and by surfacing clear, context appropriate messaging when offline, we prevent failed requests, maintaining a consistent experience, and guiding the user toward reconnecting or retrying once connectivity is restored.

### Flutter
Our Flutter development team implemented eventual connectivity strategies by integrating both Hive and SQLite for local persistence. We added the connectivity_plus package to detect real-time network changes and set up a connectivity listener to handle transitions between Wi-Fi, mobile data, and offline states. For offline-first behavior, we introduced an on-device SQLite database using sqflite  to persist user profiles and review records, ensuring they are accessible without internet. In parallel, we used Hive to store favors that had already been loaded, allowing the app to quickly retrieve recent favor data offline. The CurrentUserStateNotifier was updated to load user profiles from SQLite when offline and fetch fresh data from Supabase when online, automatically updating the local cache. Similarly, the userReviewsProvider loads reviews from SQLite offline and refreshes them upon reconnection. Immediate cache updates were also implemented so that any user profile edits, like phone number changes, are reflected both locally and on the server. Additionally, we added a SnackBar to notify users when the app detects no internet connection. All these changes maintain the original user interface, offering a seamless offline experience with automatic synchronization once connectivity returns.

---

## Local Storage Strategy

### Hive (Flutter)
For flutter we implemented a local storage strategy using Hive, a lightweight NoSQL database designed for efficient local persistence of structured data such as JSON. Hive allows us to store and retrieve the most recent favor requests quickly and without complex setup. This approach provides a fast and reliable way to maintain essential data across sessions, ensuring that users can access previously loaded content even when the app is offline. Hive was chosen over alternatives like SQLite or SharedPreferences due to its simplicity, performance, and native support for storing lists of objects, making it an ideal solution for our caching needs.

### Local Persistence with Room and DataStore (Kotlin)
In our Kotlin module we’ll persist recent favours in a lightweight on device database by using Jetpack’s Room ORM: each favour is stored as a simple entity with its JSON payload and a syncedAt timestamp, and we expose a Flow<List<FavourEntity>> so the UI always reads the latest snapshot without blocking the main thread. For very small helper data we’ll lean on Proto DataStore schema driven ideal for key value pairs so we don’t overburden Room with trivial records. This combination gives us a pure Kotlin, Jetpack first solution that keeps essential data across sessions, survives process death, and ensures offline resilience without the complexity of manual file I/O or custom serializers.

---

## Multithreading/Concurrency Strategy

### Future & Isolate (Flutter)
We introduced an on-device database using sqflite (with path_provider) to persist structured data — specifically, user profiles and review records — in a local SQLite database. This ensures that even when offline, the app can display profile information and user reviews seamlessly. The CurrentUserStateNotifier was updated to read user data from SQLite when offline and fetch fresh information from Supabase when online, writing it back to the local database. Similarly, the userReviewsProvider loads reviews locally if no network is detected and updates the SQLite records when a connection is re-established. Immediate cache updates were also implemented, so any user profile edits (such as phone number updates) are saved both locally and remotely without delay. In addition, we used Hive for lightweight local storage of favors that had already been loaded. This allows the app to quickly retrieve recent favor data without needing to make repeated network requests, improving responsiveness and ensuring that some core functionality remains available even if the user loses internet connectivity. Alongside these storage strategies, we integrated connectivity_plus to monitor online and offline status, and implemented a connectivity listener to gracefully handle network transitions. User feedback mechanisms like SnackBars were added to inform users about their connectivity state. Through these implementations, we ensured that the app meets the sprint requirement while improving both resilience and user experience during offline scenarios, without requiring major changes to the existing UI.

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

Link: [Ethics Video](https://www.youtube.com/watch?v=VOqjN96FU7k)

---
