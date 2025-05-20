# 1. Senefavores value proposition

SeneFavores redefines campus life by delivering a robust, student-exclusive platform that empowers university students to request, offer, and complete favors ranging from errands and purchases to tutoring seamlessly within a trusted community. Building on its foundation, Sprint 4 enhances this value with advanced features, actionable insights, and resilient connectivity, making it an indispensable tool for academic and social collaboration.

### Built on Implemented Features
SeneFavores now offers a comprehensive suite of tools tailored to student needs. From secure Microsoft Authentication and detailed favor management, to smart sorting based on user history, the app simplifies finding and completing tasks. Sprint 4 introduces detailed favor views, senetendero information, and a review system for completed favors, fostering accountability and trust. Offline support across all screens storing favors and profiles locally, disabling actions with clear warnings ensures uninterrupted access, even without internet. This resilience, powered by local storage strategies like Hive and Room, and concurrency models like coroutines, keeps the app responsive and reliable, adapting to real-world connectivity challenges.

### Driven by Implemented Business Questions
The app’s value is amplified by data-driven insights. Telemetry questions, such as identifying frequent crash locations, optimize performance across devices and screens, ensuring a smooth experience. User experience questions reveal response times and peak activity periods, guiding students on when to post favors for maximum engagement. Benefits from data highlight lucrative sponsorship opportunities tying peak activity to academic events like exams and campus hotspots for local partnerships. Cross-category analysis, including the percentage of reviewed completed favors, informs engagement strategies, encouraging a culture of feedback that enhances community trust.

### Supported by the Revenue Model
SeneFavores’ dual revenue model fuels its growth while delivering value. The freemium version, with interstitial ads before favor interactions, keeps the app accessible, generating revenue from every request or acceptance. The subscription tier eliminates ads and offers a daily favor with increased visibility, incentivizing upgrades with enhanced functionality. This model, refined by data on reward-based acceptance rates and activity spikes, ensures sustainability while rewarding active users, aligning financial success with student needs.

### Enhanced by Collected Data
Real-time data from Supabase, enriched by offline capabilities and caching (e.g., LRU for location data), provides a dynamic ecosystem. Students benefit from personalized favor suggestions and reliable offline access, while the app captures trends such as favor locations and review rates to attract sponsors and partners. This data-driven adaptability, as a Complex Adaptive System, anticipates demand (e.g., tutoring spikes before exams) and adjusts rewards, creating a self-improving network that maximizes engagement and monetization.

### Justification of Value
For students, SeneFavores eliminates the inefficiencies of informal favor networks, replacing awkward requests with a structured, verified platform. Its offline-first design ensures accessibility during unreliable campus Wi-Fi, while smart features and detailed interactions save time and build connections. For the university and businesses, the app’s data unlocks targeted advertising and partnerships, turning student activity into economic opportunities. This holistic value convenience, trust, and revenue potential positions SeneFavores as the ultimate campus collaboration solution, evolving with its users to meet their ever-changing needs.


# 2. Performance evaluation

## Evaluation before micro-optimizations

## Micro-optimizations design and justification

## Evaluation after micro-optimization


# 3. Implemented features by Sprint

## Sprint 2

### User Authentication & Account Management
- **Log in with Microsoft Authentication**  
  Users can sign in using Microsoft Authenticator (via Azure) on the `LogInScreen`. `UserViewModel` and `UserRepository` handle authentication with Supabase Auth, ensuring only verified university students can access the app.
- **View Profile Data**  
  Users can view their profile information (e.g., name, email, phone, profile picture, and stars/rating) on a dedicated profile screen.

### Favor Creation & Management
- **Publish a Favor**  
  Users can create and publish a favor on the `CreateFavorScreen`. This includes specifying details like title, description, category, reward, and favor time.
- **GPS for Storing Favor Location** (Sensor-Based Functionality)  
  When creating a favor, the app uses the phone’s GPS sensor (via `LocationHelper`) to capture and store the user’s location (latitude and longitude) in Supabase. This adds location context to each favor.
- **GPS-Based Restriction for Favor Creation** (Context-Aware Functionality)  
  The app restricts favor creation for "Favor" and "Compra" categories to users within campus boundaries (latitude 4.598 to 4.605, longitude -74.069 to -74.062). `LocationHelper` checks the user’s location on the `CreateFavorScreen`.
- **Average Response Time for Favors** (Type 2 Question Response)  
  On the `CreateFavorScreen`, when a user selects a favor category, the app displays the average response time for that category (e.g., "The average response time for this type of favor is: 15 minutes"), calculated using historical data from Supabase.
- **View Requested Favors**  
  Users can view a list of favors they have requested, likely on the `HistoryScreen` under the "Solicitados" tab.

### Favor Browsing & Interaction
- **List All Pending Favors**  
  Users can view a list of all pending favors on the `HomeScreen`.
- **Sort Favors by Category**  
  Favors can be sorted by category (e.g., "Favor", "Compra", "Tutoría") on the `HomeScreen`.
- **Smart Sorting Based on User History** (Smart Feature)  
  On the `HomeScreen`, favors are sorted based on the user’s history. The app prioritizes favors in the category the user accepts most frequently (e.g., "Tutoría"), using data from Supabase and managed by `FavorViewModel`.
- **Accept a Favor**  
  Users can accept a pending favor on the `FavorScreen`, updating its status to "accepted" (handled by `FavorViewModel`).
- **GPS-Based Restriction for Favor Acceptance** (Context-Aware Functionality)  
  The app restricts favor acceptance for "Favor" and "Compra" categories to users within campus boundaries, using `LocationHelper` on the `FavorScreen`.

### Navigation & UI
- **Bottom Navigation Bar**  
  The app includes a `BottomNavigationBar` for easy navigation between main screens: "Home" (`HomeScreen`), "Create Favor" (`CreateFavorScreen`), and "History" (`HistoryScreen`).
- **Account Access from Header**  
  The `SenefavoresHeader` includes an account icon that navigates to the account/profile screen.

### Data Management & External Integration
- **Supabase Connection** (External Service Integration)  
  The app integrates with Supabase for data persistence and authentication. `FavorRepository` and `UserRepository` manage favor data (e.g., creating, fetching, updating favors) and user data (e.g., profiles, authentication), ensuring real-time synchronization and secure storage.


## Sprint 3

### User Authentication & Account Management
- **Log out**  
  Users can log out of the app, likely from the account or profile section.
- **Change Password**  
  Users can change their password in their profile.
- **View Profile Reviews**  
  Users can view reviews associated with their profile, likely showing feedback from other users about their favor interactions.
- **Offline Support for Login and Registration**  
  On the `LogInScreen` and registration screen, if there’s no internet connection, the app blocks login/registration attempts and displays a warning: "No connection."
- **Offline Support for Account Information**  
  On the account screen, user profile information (e.g., name, email, phone) is stored in local storage and displayed even when offline. The "Change Password" button is disabled with a warning: "Connect to the internet to change your password."
- **Offline Support for Change Password**  
  On the change password screen, the "Change Password" button is blocked when offline, displaying a warning: "Connect to the internet to change your password."

### Favor Creation & Management
- **Cancel a Favor**  
  On the `PendingFavorDetailScreen` and `AcceptedFavorDetailScreen`, users can cancel a favor they requested by updating its status to "cancelled" (handled by `FavorViewModel`).
- **Offline Support for Favor Creation**  
  On the `CreateFavorScreen`, if there’s no internet connection, the app displays a warning: "The favor will be published when there is an internet connection." The favor is saved locally, and on the `HistoryScreen`, it appears with an indication that it’s "pending publication."

### Favor Browsing & Interaction
- **Sort Favors by Publish Time**  
  Favors can be sorted by publish time in ascending or descending order on the `HomeScreen`.
- **View Accepted Favors**  
  Users can view a list of favors they have accepted, likely on the `HistoryScreen` under the "Aceptados" tab.
- **Offline Support for Home Screen**  
  On the `HomeScreen`, pending favors are saved in local storage and displayed even when offline. A warning "No connection" is shown, but the list remains accessible.
- **Offline Support for History Screen**  
  On the `HistoryScreen`, requested and accepted favors are saved in local storage and displayed when offline. A warning "No connection" is shown, and buttons (e.g., "Cancelar", "Finalizar", "Hacer Reseña") are disabled.
- **Offline Support for Favor Acceptance**  
  On the `FavorScreen`, the "Accept" button is disabled when offline, with a warning: "No connection. Connect to the internet to accept favors."

### Review & Rating System
- **Submit a Review**  
  After a favor is completed, users can submit a review for the senetendero on the review screen (accessed from `DoneFavorDetailScreen` via the "Hacer Reseña" button). This likely includes a rating (stars) and comments.
- **Offline Support for Reviews**  
  On the review screen (accessed from `DoneFavorDetailScreen`), the "Submit Review" button (e.g., "Hacer Reseña") is blocked when offline, displaying a warning: "No connection."

### Additional Features
- **Favor Status Tracking**  
  The app tracks favor statuses ("pending", "accepted", "done", "cancelled") and displays them on the detail screens with appropriate colors (e.g., green for "Finalizado", yellow for "Pendiente", green for "Aceptado").
- **Favor Time Specification**  
  Users can specify a `favor_time` when creating a favor, which is stored and displayed as part of the favor details.

## Sprint 4

### Favor Browsing & Interaction
- **View Favor Details**  
  Users can view detailed information about a favor (e.g., title, description, category, reward, location, status, requester/senetendero info) on the `DoneFavorDetailScreen`, `PendingFavorDetailScreen`, and `AcceptedFavorDetailScreen`.
- **Finalize an Accepted Favor**  
  On the `AcceptedFavorDetailScreen`, users can mark a favor as "done" by updating its status (handled by `FavorViewModel`).
- **Cancel an Accepted Favor**  
  On the `AcceptedFavorDetailScreen`, users can mark a favor as "canelled" by updating its status (handled by `FavorViewModel`).
- **Cancel a Pending Favor**  
  On the `PendingFavorDetailScreen`, users can mark a favor as "canelled" by updating its status (handled by `FavorViewModel`).
- **View Senetendero Information**  
  On the `AcceptedFavorDetailScreen`, users can view detailed information about the senetendero (e.g., name, email, phone, profile picture, rating) via a dialog.
- **Make a review on a Completed Favor**  
  On the `DoneFavorDetailScreen`, users can make a review on a completed favor (handled by `FavorViewModel`).
- **Offline Support for DoneFavorDetailScreen**  
  On the `DoneFavorDetailScreen`, a "No connection" warning is shown, and buttons ("Hacer Reseña") are disabled.
- **Offline Support for PendingFavorDetailScreen**  
  On the `PendingFavorDetailScreen`, a "No connection" warning is shown, and buttons ("Cancelar") are disabled.
- **Offline Support for AcceptedFavorDetailScreen**  
  On the `AcceptedFavorDetailScreen`, a "No connection" warning is shown, and buttons ("Finalizar, Cancelar, Senetendero") are disabled.


# 3. Implemented BQ by Sprint

## Sprint 2

### Type 1 – App's Telemetry
- What are the main causes of app crashes?
- What is the average response time of the app on different devices and operating system versions? 

### Type 2 - Direct user experience improvement
- What is the average time it takes for users to receive a first response to their requests? 

### Type 4 - Benefits from data
- Which favor categories could be most attractive to potential sponsors or companies interested in targeted advertising?
- What are the campus locations where favors are most frequently requested, and how could partnerships with local businesses benefit from this data?

### Type 5 - Cross category
- When during the semester does the app see peak activity, and how can we leverage these spikes to improve monetization and engagement?

## Sprint 3

### Type 1 – App's Telemetry
- What is the average response time of each screen?
- What is the average response time of the app through time?

### Type 2 - Direct user experience improvement
- How many users have posted a favor request but have not received any responses in the last 24 hours? 
- At what time shows the highest request and response activity, allowing us to suggest the best times to post? 
- What is the acceptance rate of requests based on the offered reward and category? 

### Type 5 - Cross category
- What percentage of active users engage in both offering and requesting?

## Sprint 4

### Type 1 – App's Telemetry
- Where do crashes occur most frequently in the app?

### Type 4 - Benefits from data
- How do peak activity periods correlate with academic events (e.g., exams or project deadlines), and what monetization strategies could capitalize on these trends?

### Type 5 - Cross category
- What percentage of completed favors receive a review, and how can this metric guide improvements in user engagement or review incentives?

# 4. Eventual Connectivity Strategies

### Kotlin

Our “Eventual Connectivity Strategy” uses a single NetworkChecker utility to probe Android’s ConnectivityManager and determine whether the device has both Internet and validated network capabilities. Each screen performs this check as soon as it enters composition, updating an isOnline state that drives the UI: on the CreateFavorScreen, we immediately present a blocking AlertDialog (“Estás sin conexión”) that routes users back to Home if they’re offline, while on the Home and History screens we render a centered message informing the user of their disconnected status. By gating all network-dependent actions on this flag and by surfacing clear, context appropriate messaging when offline, we prevent failed requests, maintaining a consistent experience, and guiding the user toward reconnecting or retrying once connectivity is restored.

### Flutter
Our Flutter development team implemented eventual connectivity strategies by integrating both Hive and SQLite for local persistence. We added the connectivity_plus package to detect real-time network changes and set up a connectivity listener to handle transitions between Wi-Fi, mobile data, and offline states. For offline-first behavior, we introduced an on-device SQLite database using sqflite  to persist user profiles and review records, ensuring they are accessible without internet. In parallel, we used Hive to store favors that had already been loaded, allowing the app to quickly retrieve recent favor data offline. The CurrentUserStateNotifier was updated to load user profiles from SQLite when offline and fetch fresh data from Supabase when online, automatically updating the local cache. Similarly, the userReviewsProvider loads reviews from SQLite offline and refreshes them upon reconnection. Immediate cache updates were also implemented so that any user profile edits, like phone number changes, are reflected both locally and on the server. Additionally, we added a SnackBar to notify users when the app detects no internet connection. All these changes maintain the original user interface, offering a seamless offline experience with automatic synchronization once connectivity returns.


# 5. Local Storage Strategies

### Hive (Flutter)
For flutter we implemented a local storage strategy using Hive, a lightweight NoSQL database designed for efficient local persistence of structured data such as JSON. Hive allows us to store and retrieve the most recent favor requests quickly and without complex setup. This approach provides a fast and reliable way to maintain essential data across sessions, ensuring that users can access previously loaded content even when the app is offline. Hive was chosen over alternatives like SQLite or SharedPreferences due to its simplicity, performance, and native support for storing lists of objects, making it an ideal solution for our caching needs.

### Local Persistence with Room and DataStore (Kotlin)
In our Kotlin module we’ll persist recent favours in a lightweight on device database by using Jetpack’s Room ORM: each favour is stored as a simple entity with its JSON payload and a syncedAt timestamp, and we expose a Flow<List<FavourEntity>> so the UI always reads the latest snapshot without blocking the main thread. For very small helper data we’ll lean on Proto DataStore schema driven ideal for key value pairs so we don’t overburden Room with trivial records. This combination gives us a pure Kotlin, Jetpack first solution that keeps essential data across sessions, survives process death, and ensures offline resilience without the complexity of manual file I/O or custom serializers.


# 6. Multithreading/Concurrency Strategies

### Future & Isolate (Flutter)
We introduced an on-device database using sqflite (with path_provider) to persist structured data specifically, user profiles and review records in a local SQLite database. This ensures that even when offline, the app can display profile information and user reviews seamlessly. The CurrentUserStateNotifier was updated to read user data from SQLite when offline and fetch fresh information from Supabase when online, writing it back to the local database. Similarly, the userReviewsProvider loads reviews locally if no network is detected and updates the SQLite records when a connection is re-established. Immediate cache updates were also implemented, so any user profile edits (such as phone number updates) are saved both locally and remotely without delay. In addition, we used Hive for lightweight local storage of favors that had already been loaded. This allows the app to quickly retrieve recent favor data without needing to make repeated network requests, improving responsiveness and ensuring that some core functionality remains available even if the user loses internet connectivity. Alongside these storage strategies, we integrated connectivity_plus to monitor online and offline status, and implemented a connectivity listener to gracefully handle network transitions. User feedback mechanisms like SnackBars were added to inform users about their connectivity state. Through these implementations, we ensured that the app meets the sprint requirement while improving both resilience and user experience during offline scenarios, without requiring major changes to the existing UI.

### Concurrency with Coroutines & WorkManager (Kotlin)
We’ll adopt a coroutine based model where all non UI work, such as network calls, data storage or heavier data processing, runs off the main thread on appropriate background dispatchers. The UI thread remains entirely free for rendering. Any longer lived synchronization or cleanup tasks are handed off to our background work framework which manages retries and system constraints. This approach keeps the user interface smooth, simplifies our concurrency code, and relies solely on Kotlin’s native tooling rather than platform specific hacks.


# 7. Caching Strategies

### Hive (Flutter)
To support offline access and improve load performance, we implemented a persistent caching strategy using the local storage setup provided by Hive. By leveraging Hive's lightweight, high-speed NoSQL database, we are able to cache favor request data directly on the device, ensuring it persists across sessions. This allows users to access previously fetched content even without an internet connection. Our caching layer is tightly integrated with the app’s data flow, enabling quick reads and writes while maintaining data integrity. This persistent caching strategy enhances the user experience by reducing loading times and providing a reliable fallback when network access is unavailable, all without the complexity of more traditional database solutions.

### LRU (Kotlin)
We’ll implement a simple in memory LRU cache (using Androids LruCache<K, V>) to store each user last‐known location and the exact timestamp when the app was last used. On any screen or background operation that needs geo-data, we first consult this cache, if the entry exists (and isn’t older than our chosen freshness window, 30 seconds), we instantly retrieve its Location object and associated LocalDateTime in O(1) time and update the UI without invoking the location services or hitting the network; if it’s missing or stale, we launch a coroutine to fetch fresh coordinates, insert the new (location, timestamp) pair into the LRU cache, and then notify observers. Because LruCache automatically evicts the least recently used entries under memory pressure, we get good performance and negligible risk of leaks or manual cleanup because all is within pure Kotlin and Jetpack libraries.


# Ethics Component
Video

