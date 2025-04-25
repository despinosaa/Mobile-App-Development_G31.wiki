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

For our favor app, we adopted the Network Falling Back to Cache strategy as our eventual connectivity solution. This approach ensures that users always see relevant content, even when there is no internet connection. When the app is opened with an active connection, it fetches the latest 50 favor requests from Supabase, displays them to the user, and stores them locally using Hive or SQLite. If the app is opened without connectivity, or if the request to Supabase fails due to a network error or server issue, the app automatically loads and displays the most recently cached favor data. This ensures continuity of experience, allowing users to browse favor requests even in offline environments. Additionally, if the connection is lost while browsing or submitting a favor, the app queues the actions locally and retries them once the connection is restored, notifying the user that the operation will be completed later. This strategy was chosen to provide a robust user experience that prioritizes real-time data when available but guarantees functionality during offline scenarios. It aligns with our application's goals of responsiveness, reliability, and user trust.

---

## Local Storage Strategy

### Hive (Flutter)
For flutter we implemented a local storage strategy using Hive, a lightweight NoSQL database designed for efficient local persistence of structured data such as JSON. Hive allows us to store and retrieve the most recent favor requests quickly and without complex setup. This approach provides a fast and reliable way to maintain essential data across sessions, ensuring that users can access previously loaded content even when the app is offline. Hive was chosen over alternatives like SQLite or SharedPreferences due to its simplicity, performance, and native support for storing lists of objects, making it an ideal solution for our caching needs.

---

## Multithreading/Concurrency Strategy

### Future & Isolate (Flutter)
We implemented a multithreading strategy using Futures and Isolates, which are native concurrency mechanisms in Flutter. We use Futures to handle non-blocking operations such as fetching favors from Supabase and writing to local storage with Hive, allowing these tasks to run asynchronously without interrupting the UI thread. Additionally, for more demanding tasks such as parsing large JSON responses or preparing complex data to display we utilize Isolates, which execute code in a separate memory space, ensuring that heavy processing does not affect the responsiveness of the app. With this approach, we fulfill the requirement of incorporating at least one multithreading strategy, ensuring better performance and a smooth user experience even under concurrent workloads.

---

## Caching Strategy

---

## Explanation of Strategies Implemented by Other Team Members

---

## Ethics and Best Practices

---
