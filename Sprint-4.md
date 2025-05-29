# 1. Senefavores value proposition

SeneFavores redefines campus life by delivering a robust, student-exclusive platform that empowers university students to request, offer, and complete favors ranging from errands and purchases to tutoring seamlessly within a trusted community. Building on its foundation, Sprint 4 enhances this value with advanced features, actionable insights, and resilient connectivity, making it an indispensable tool for academic and social collaboration.

### Built on Implemented Features
SeneFavores now offers a comprehensive suite of tools tailored to student needs. From secure Microsoft Authentication and detailed favor management, to smart sorting based on user history, the app simplifies finding and completing tasks. Sprint 4 introduces detailed favor views, senetendero information, and a review system for completed favors, fostering accountability and trust. Offline support across all screens storing favors and profiles locally, disabling actions with clear warnings ensures uninterrupted access, even without internet. This resilience, powered by local storage strategies like Hive and Room, and concurrency models like coroutines, keeps the app responsive and reliable, adapting to real-world connectivity challenges.

### Driven by Implemented Business Questions
The apps value is amplified by data-driven insights. Telemetry questions, such as identifying frequent crash locations, optimize performance across devices and screens, ensuring a smooth experience. User experience questions reveal response times and peak activity periods, guiding students on when to post favors for maximum engagement. Benefits from data highlight lucrative sponsorship opportunities tying peak activity to academic events like exams and campus hotspots for local partnerships. Cross-category analysis, including the percentage of reviewed completed favors, informs engagement strategies, encouraging a culture of feedback that enhances community trust.

### Supported by the Revenue Model
SeneFavores dual revenue model fuels its growth while delivering value. The freemium version, with interstitial ads before favor interactions, keeps the app accessible, generating revenue from every request or acceptance. The subscription tier eliminates ads and offers a daily favor with increased visibility, incentivizing upgrades with enhanced functionality. This model, refined by data on reward-based acceptance rates and activity spikes, ensures sustainability while rewarding active users, aligning financial success with student needs.

### Enhanced by Collected Data
Real-time data from Supabase, enriched by offline capabilities and caching (e.g., LRU for location data), provides a dynamic ecosystem. Students benefit from personalized favor suggestions and reliable offline access, while the app captures trends such as favor locations and review rates to attract sponsors and partners. This data-driven adaptability, as a Complex Adaptive System, anticipates demand (e.g., tutoring spikes before exams) and adjusts rewards, creating a self-improving network that maximizes engagement and monetization.

### Justification of Value
For students, SeneFavores eliminates the inefficiencies of informal favor networks, replacing awkward requests with a structured, verified platform. Its offline-first design ensures accessibility during unreliable campus Wi-Fi, while smart features and detailed interactions save time and build connections. For the university and businesses, the apps data unlocks targeted advertising and partnerships, turning student activity into economic opportunities. This holistic value convenience, trust, and revenue potential positions SeneFavores as the ultimate campus collaboration solution, evolving with its users to meet their ever-changing needs.


# 2. Performance evaluation

## Evaluation before micro-optimizations

### Flutter profiling

#### Scenario 1. Create favor
Action: User submits a request for a favor through the app, specifying details.
Explanation: This scenario involves a user initiating a favor request, which is stored in the apps database and made visible to other users who can offer help. It tests the apps ability to handle data input, validation, and storage.
<p float="left">
  <img src="https://github.com/user-attachments/assets/c5ddfdaf-9cf0-4c2c-8d10-ea49d5dd06df" width="200"/>
  <img src="https://github.com/user-attachments/assets/1e06402a-91e5-4aa1-9ab4-557229f26138" width="200"/>
  <img src="https://github.com/user-attachments/assets/9d62254c-90fd-484e-8934-d1d6b27c1c7b" width="200"/>
</p>


![image](https://github.com/user-attachments/assets/767e8c47-729a-45fa-81f6-67f2ffe7584f)
GPU profiling report

![image](https://github.com/user-attachments/assets/fd7816f7-022a-4cc6-8d1e-7174ec5cab17)
Memory profiling report

![image](https://github.com/user-attachments/assets/b2a11226-5fd6-4df0-9365-ce4c1fe0c736)
Performance profiling report

##### GPU Rendering Analysis
According to the data captured in the Flutter DevTools Performance tab, the application exhibits consistent UI thread activity, accompanied by notable jank during several execution windows. The reported average frame rate is approximately 50 FPS, which is notably below the ideal 60 FPS target. Multiple frame bars exceed the 16-millisecond rendering budget, with clear red jank indicators. This issue is particularly pronounced between frames 137 and 160, where spikes in both UI and Raster frame times suggest simultaneous strain on the UI thread and the GPU.

These rendering delays are often symptomatic of expensive widget builds, deep widget trees, or intensive painting operations. The issue may be further exacerbated by high-frequency user interactions, such as scrolling, form editing, or dynamic layout rendering. The elevated raster time, in particular, points to the GPU being burdened with redundant paint cycles—potentially due to gradients, large images, shadows, or complex composition layers being redrawn too frequently.

It is essential to consider that this performance profiling was conducted in debug mode, which introduces additional diagnostic overhead and disables compiler optimizations. While performance in release mode would likely improve, the current level of jank is significant enough that similar challenges may still manifest—albeit to a lesser extent. The underlying inefficiencies detected here warrant attention, regardless of build mode.

To mitigate the issue, it is recommended that the development team implement RepaintBoundary widgets around UI segments that remain static across frames. This approach can effectively cache rendered layers and reduce GPU workload. Additional strategies include limiting setState usage, promoting use of const constructors, and refactoring widget structures to reduce rebuild overhead.

##### Overdrawing
Although Flutter DevTools currently lacks a built-in overdraw heatmap, indirect evidence of overdrawing can be derived from the performance data—particularly from frame timing irregularities during visually complex user interactions. Overdraw occurs when multiple widgets render over the same pixel area without being properly clipped or layered efficiently, causing the GPU to repeat work unnecessarily.

This pattern is especially prevalent in Flutter applications that use deeply nested Stack widgets, Container layers with decorative elements like shadows or borders, or UI lists that aggressively repaint off-screen items. The raster time spikes visible in the profiler are suggestive of such conditions. While the frames do not exceed the jank threshold in this session, the consistency of raster time variation implies inefficiencies rooted in the visual layer hierarchy.

To further investigate this, developers are encouraged to activate debugDrawOverdraw within the Flutter framework, or use Android’s system-level "Show GPU Overdraw" setting. These tools can visually highlight which parts of the screen are being overdrawn, enabling targeted optimizations.

Optimizations in this area should prioritize flattening widget trees, replacing opaque elements with transparent counterparts when decorative layers are not essential, and minimizing layout overlap through Visibility, Opacity, and Offstage. These changes not only reduce rendering overhead but also extend battery life and improve responsiveness on lower-end devices.

##### Memory Management
Memory profiling revealed a total Dart heap size of approximately 118.2 MB, which remained steady throughout the profiling session. The memory chart displayed a series of regular garbage collection (GC) events, marked by blue dots. This behavior indicates effective memory reclamation and suggests that short-lived objects are not being retained longer than necessary. There are no visible signs of memory leaks or excessive memory growth over time.

A breakdown of instance usage shows that lightweight models such as FavorModel, Push, Message, and Binding dominate the memory landscape. Even the most instantiated class, FavorModel, occupies only 6.3 KB across 100 instances. Importantly, no class shows uncontrolled growth or heap dominance, reinforcing the conclusion that memory management is disciplined and efficient.

Given the architecture of the application, which relies on reactive streams (e.g., via BehaviorSubject) and in-memory state management, special care should be taken to dispose of stream subscriptions when they are no longer in use. Retained subscriptions are a common source of memory leaks in Flutter applications. While this session did not show leak symptoms, tools such as leak_tracker can offer valuable assistance in confirming proper cleanup of long-lived objects.

Although no heap dumps or anomalous allocations are evident in this run, it is advised that heap snapshot comparisons be conducted before and after critical user flows (e.g., navigation, image uploads, bulk edits). Doing so can reveal hidden references and prevent regressions as application complexity grows.

##### Threading
Threading analysis based on the CPU Profiler indicates that the application largely adheres to Flutter’s single-isolate model, with the UI thread handling all layout, build, and paint operations. The flame chart reveals a concentration of processing time in methods such as _drawFrame, SchedulerBinding.handleDrawFrame, and BuildScope._flushDirtyElements. These entries suggest that the UI thread is undertaking a substantial workload, particularly during widget rebuilds and layout recalculations.

Despite this, asynchronous execution appears to be handled appropriately in the application. The use of Future and async/await ensures that I/O-bound operations, such as reading and writing to SharedPreferences, are non-blocking and executed outside of frame rendering cycles. This design prevents UI freezes during tasks like saving or loading data and is a core strength of the application’s architecture.

However, the lack of dedicated background isolates indicates untapped multithreading potential. Long-running operations—such as serializing JSON, performing image processing, or complex sorting/filtering—could be offloaded to Dart isolates via the compute() function. This would reduce frame-time pressure on the main isolate and improve responsiveness during interaction-heavy workflows.

In summary, the threading model demonstrates sound async design, but could benefit from additional concurrency in select operations. By identifying and migrating computationally expensive logic to background threads, the application could further optimize frame consistency and system resource distribution.


#### Scenario 2. Accept Favor
Action: User selects a favor that he/she would like to perform and accepts it.
Explanation: This scenario involves a user accepting a favor request, which is stored in the apps database and made visible to other users who requested it and accepted it. It tests the apps ability to handle user activity.

<p float="left">
  <img src="https://github.com/user-attachments/assets/0df978f7-9620-4f21-819a-38a6304b436c" width="200"/>
  <img src="https://github.com/user-attachments/assets/2e8833cb-d721-490e-82a6-240e4114aebc" width="200"/>
  <img src="https://github.com/user-attachments/assets/def89ff0-fd92-436d-865e-74ec8a201943" width="200"/>
  <img src="https://github.com/user-attachments/assets/71505503-bfd9-4f4d-81f9-0d9753544218" width="200"/>
</p>


![image](https://github.com/user-attachments/assets/b007a830-5b89-41fe-9878-782b494b4190)
GPU profiling report

![image](https://github.com/user-attachments/assets/f73b2c14-e95a-473a-ac33-dd3869138f0d)
Memory profiling

![image](https://github.com/user-attachments/assets/db67dbd9-7027-483a-a133-e496118f9820)
Performance profiling

#### GPU Rendering Analysis
According to the performance data observed in Flutter DevTools, the application runs at an average frame rate of approximately 50 frames per second (FPS). While this falls below the optimal 60 FPS threshold, the profiler indicates that no slow frames (jank) were detected during the session, which suggests a reasonably efficient rendering pipeline in this particular test. Nevertheless, the variability in frame times points to potential inconsistencies in the workload per frame, particularly in sections where the UI and raster frame times deviate more significantly.

These fluctuations likely arise from dynamic widget rebuilding or complex UI rendering, especially during user interaction events such as navigation, animations, or live list updates. When widgets rebuild excessively or layouts shift frequently, rendering becomes more volatile even if performance technically remains within the target frame budget. Although these micro-delays may go unnoticed visually in some cases, they still reflect areas for optimization within the rendering pipeline.

It is important to note that all data was collected in debug mode, where performance metrics are known to be less accurate due to additional runtime overhead. However, even within this context, the data reveals signs of rendering inefficiencies that could persist in release builds, albeit less noticeably. As such, this performance profile still serves as a valid indicator of where further improvements might be beneficial.

To enhance GPU rendering performance, strategies such as wrapping infrequently changing widgets with RepaintBoundary, minimizing redundant setState calls, and leveraging const constructors were identified as potential improvements. These changes would help reduce paint operations and maintain a more stable frame rate across user interactions.

#### Overdrawing
Although DevTools does not provide explicit overdraw visualizations, the collected data suggests a moderate risk of overdrawing, inferred from frame time inconsistencies and CPU activity during layout and paint operations. Overdrawing occurs when multiple layers of widgets are rendered on top of each other unnecessarily, causing the GPU to redraw the same screen pixels multiple times in a single frame.

Flutter applications are particularly susceptible to overdraw in cases where nested Stack, Container, or decorative widgets (e.g., shadows, background gradients, and borders) are used without clipping or visibility optimizations. In the reviewed session, raster frame times exhibit frequent mild spikes—an indication that although frame budget limits are not exceeded, the GPU is performing more work than necessary due to overlapping UI elements.

While not directly measured here, it is likely that some UI structures—especially those involving dynamic layouts or scrollable lists—are incurring avoidable rendering costs. The use of tools like debugDrawOverdraw or Android’s GPU overdraw visualization is recommended for real-time detection of such inefficiencies.

As a recommendation, the report suggests reducing overdraw by simplifying layout hierarchies, combining visual layers, limiting use of non-transparent backgrounds, and employing conditional widget rendering (Visibility, Offstage, Opacity). Such strategies could further decrease the raster workload and lead to even smoother user interface performance.

#### Memory Management
The memory profiling session reveals that the application maintains a stable Dart heap usage of around 118.2 MB, with no evidence of memory leaks or uncontrolled allocation patterns. The memory chart shows consistent behavior over time, punctuated by regular garbage collection (GC) events, denoted by blue markers. These GC activities suggest that short-lived objects are being cleaned up effectively and that there is no accumulation of unused memory.

Instance data highlights several lightweight classes (e.g., FavorModel, Push, Message, etc.), none of which show excessive memory retention. The most frequent class, FavorModel, accounts for only 6.3 KB across 100 instances. No signs of class instance growth or retained references are observed, indicating that memory is being efficiently reclaimed across interaction cycles.

Given the reactive architecture of the application—particularly the use of BehaviorSubject and stream-based state management—care should be taken to ensure all stream subscriptions are properly disposed of when no longer needed. While no issues were observed in this session, tools such as leak_tracker are recommended to identify possible memory leaks tied to long-lived widgets or controllers.

Overall, the memory profile indicates strong memory discipline, with healthy GC patterns, stable RAM usage, and well-contained heap growth. These behaviors are essential for scalable, real-time applications and are a sign of a well-managed Flutter state architecture.

#### Threading
The CPU Profiler's flame chart reveals that the majority of the app's processing time occurs within the main isolate, especially during frame rendering and widget lifecycle methods such as drawFrame, handleDrawFrame, and flushDirtyElements. These functions indicate that while the UI thread is appropriately handling frame processing, it is also doing a significant amount of synchronous work during frame construction.

The application leverages Dart’s async/await and Future features effectively for handling asynchronous operations such as disk I/O (e.g., SharedPreferences usage). This design choice helps prevent main-thread blocking in most user-initiated tasks. However, based on profiler data, it is evident that rendering and layout calculations are still heavily loaded, and there is little evidence of offloading complex operations to background isolates.

While no explicit thread contention or synchronous blocking was detected, the concentration of activity on the UI thread suggests that operations such as parsing, sorting, and updating complex data structures could benefit from execution in dedicated Dart isolates. This would free the main isolate to focus on rendering, thereby enhancing frame pacing and responsiveness during complex interactions.

In conclusion, while the threading model in this application avoids major pitfalls such as main-thread locks or UI freezing, there is untapped potential to further enhance performance by shifting heavier non-UI workloads to background execution contexts. Doing so would distribute system resources more efficiently and lead to smoother runtime behavior, especially as app complexity increases.


#### Scenario 3. Marked Favor As Done
Action: User marks a favor that it has requested as done.
Explanation: This scenario involves a user marking a favor request that a user has requested as donde, assuming that another user already completed the request and the user who has requested this faver marks it as done.

<p float="left">
  <img src="https://github.com/user-attachments/assets/ce99a377-a4f2-491b-a4de-cfb15b24fca6" width="160" style="margin:5px"/>
  <img src="https://github.com/user-attachments/assets/15f40536-80d6-4b3f-97e7-24ff39ac301e" width="160" style="margin:5px"/>
  <img src="https://github.com/user-attachments/assets/c86765a8-ee96-4f4f-85e5-0b5f36162fcf" width="160" style="margin:5px"/>
  <img src="https://github.com/user-attachments/assets/4d71b33c-26cb-444c-aea5-3de1f1f32f93" width="160" style="margin:5px"/>
  <img src="https://github.com/user-attachments/assets/5ed58c41-0845-4ca4-9fa3-783c872c5d35" width="160" style="margin:5px"/>
  <img src="https://github.com/user-attachments/assets/28e7aafa-658e-407d-8235-4f76e0805407" width="160" style="margin:5px"/>
</p>

![image](https://github.com/user-attachments/assets/9fcd3b89-0f17-444e-8045-f826acdb6e97)
CPU profiling

![image](https://github.com/user-attachments/assets/2b80c8bb-cb36-4d29-8445-43b384dbed30)
Memory profiling

![image](https://github.com/user-attachments/assets/44f9debb-ded0-4ee2-b74e-f574ed85e566)
Performance profiling

#####  GPU Rendering Analysis
The GPU rendering performance of the application exhibits signs of stress and inefficiency, as evidenced by the Flutter DevTools performance timeline. The graph indicates an average framerate of approximately 50 frames per second (FPS), which is below the ideal target of 60 FPS for fluid and responsive UI rendering. Several red bars are present, indicating frames that exceeded the 16ms rendering budget—these are clear symptoms of jank, meaning some frames were too slow to render smoothly.

Between frames indexed roughly from 137 to 160, there is a dense cluster of red jank bars where both UI and Raster times spike concurrently. This pattern signifies that both the UI thread and GPU are overloaded simultaneously. Such bottlenecks often stem from a combination of intensive layout rebuilding and heavy painting operations, particularly during complex user interactions like scrolling through lists, navigating between pages, or interacting with widgets that trigger visual state changes.

Additionally, the performance profile was captured in debug mode, as noted by the yellow warning banners across the tool interfaces. While debug mode inherently adds overhead due to assertions and instrumentation, the extent of frame delay observed still reflects real bottlenecks that are likely to persist in release builds, albeit in a reduced form. These bottlenecks are especially concerning when they align with key interactive moments in the user flow.

To address GPU inefficiencies, it is recommended that the development team employs RepaintBoundary widgets to isolate static portions of the UI. This allows the rendering engine to cache and reuse previously painted areas instead of redrawing them each frame. Furthermore, reducing widget rebuilds, leveraging const constructors, and minimizing unnecessary animations can help maintain consistent rasterization performance.

#####  Overdrawing
Though Flutter DevTools does not include a direct visualization of overdraw, inferences can be drawn from the observed rendering behavior and performance timeline. Overdrawing occurs when multiple widgets are painted over the same pixel unnecessarily. This is usually a result of stacked opaque widgets, misused layout structures like Stack, Positioned, or overuse of Container widgets with non-transparent backgrounds.

The presence of numerous red jank bars and raster time spikes suggests that the rendering pipeline is doing more paint work than required. This points to the likelihood of overdraw occurring frequently across the interface. For instance, screen transitions or list scrolling might be triggering repaints across large sections of the screen—even those that remain visually unchanged—thus introducing redundant GPU load.

To mitigate this, developers should consider enabling the debugDrawOverdraw setting within the Flutter framework or activating the GPU Overdraw visualization on Android devices. These tools visually highlight regions of the UI where pixels are drawn multiple times. Using this information, problematic areas can be isolated and redesigned to eliminate unnecessary visual overlap.

Optimizing overdraw involves flattening the widget hierarchy, minimizing decorative elements like shadows or gradients where not necessary, and conditionally rendering widgets using constructs like Visibility, Opacity, and Offstage. Reducing overdraw not only improves frame rendering time but also conserves battery life—an essential factor for mobile applications.

#####  Memory Management
The memory profile obtained from the DevTools session indicates a stable and well-contained memory footprint. The Dart heap is reported to be around 118.2 MB, and this value shows minimal fluctuation throughout the recorded period. Regular garbage collection (GC) events are displayed as blue dots on the memory timeline, signaling that memory cleanup is occurring consistently and automatically. This is a sign of healthy memory behavior and suggests that temporary objects are not being retained unnecessarily.

The instance breakdown further supports this conclusion. Lightweight classes such as FavorModel, Push, Message, and Binding are all present in moderate numbers, but they consume very little memory (e.g., FavorModel occupies only 6.3 KB across 100 instances). There are no suspicious objects accumulating in memory over time, and the class memory distribution appears balanced and predictable, which is critical for long-term scalability.

Despite this positive outcome, it is essential to maintain good hygiene when working with streams and reactive state management. Given that the application uses BehaviorSubject-based in-memory layers and reactive streams, lingering subscriptions can easily lead to memory leaks if not disposed of properly. Although none are observed in this session, it is advisable to utilize tools such as the leak_tracker Dart package to periodically validate the lifecycle of objects and detect potential leaks early.

Lastly, even though no heap snapshots or allocation spikes were found, additional memory diagnostics could be performed during heavy user interaction sessions—like image uploads, deep navigation, or editing tasks. Running heap diffs before and after such actions may expose hidden retention issues and offer early warnings about objects that fail to be released.

##### Threading
Threading analysis reveals that the application is largely operating within Flutter’s main isolate (UI thread), with most workload centered around layout, rendering, and repainting operations. The flame chart shows significant activity in methods such as _drawFrame, SchedulerBinding.handleDrawFrame, and BuildScope.flushDirtyElements, which implies that the UI thread is undertaking a heavy processing load during each frame render cycle.

The use of asynchronous constructs (Future, async/await) is evident in the application’s architecture, particularly around I/O operations such as storing or retrieving data from SharedPreferences. This use of async ensures that file and disk operations do not block the main thread, helping to maintain UI responsiveness. However, based on the profiling results, it appears that heavy work is still being performed synchronously on the main isolate during frame construction phases.

This bottleneck indicates that while the app avoids blocking the UI thread for I/O, it does not yet leverage background isolates for compute-intensive operations like JSON parsing, complex filtering, or image manipulation. Using the compute() function or spawning custom isolates can greatly enhance responsiveness by distributing workload across multiple threads, especially when dealing with large datasets or animated interfaces.

In summary, the current threading implementation is functionally correct but could be improved through greater parallelism. Identifying specific UI workflows that induce frame drops—then moving those workloads off the UI thread—can significantly boost performance. As app complexity scales, embracing concurrency will be critical for delivering a consistently smooth user experience.









---

### Kotlin profiling

#### Scenario 1. Create favor 
Action: User submits a request for a favor through the app, specifying details.
Explanation: This scenario involves a user initiating a favor request, which is stored in the apps database and made visible to other users who can offer help. It tests the apps ability to handle data input, validation, and storage.

##### Threading
**Main thread**

![image](https://github.com/user-attachments/assets/f64d048f-40d2-4517-b906-cd087e68b5f2)

In this picture we can see the Profilers summary for the apps main thread (ple.senefavores) over a 17.78 s capture. The state breakdown shows it spending most of its time sleeping (≈71 %), with ≈18 % running and occasional runnable and waiting slices. The “Longest running events” list highlights frame related work Choreographer#doFrame calls of ~150 ms, animation and Recomposer:recompose tasks of ~127 ms, indicating that a significant portion of time is spent driving UI updates and recomposition on the main thread.

**RenderThread**

![image](https://github.com/user-attachments/assets/10e37e5c-2d14-492c-825b-d10f85b262f9)

In this picture we can see the RenderThreads summary view, where nearly all of its 17.78 s capture (~99 %) shows “No thread activity,” punctuated by six short sleeping intervals. A handful of DrawFrames, dispatchFrameCallbacks, and prepareAndDraw events each lasting ~20–23 ms demonstrate that actual GPU command emission is infrequent and generally completes within the per-frame budget.

**GPU completion**

![image](https://github.com/user-attachments/assets/59a9ed62-b502-4b9b-9850-ab9de52e6570)

In this picture we can see the dedicated GPU completion threads timeline. It spends the bulk of its time sleeping (≈88 %), waking only to wait for GPU work to finish. The “waiting for GPU completion” events dominate the top 10 list, lasting up to ~3 ms, reflecting the CPUs synchronization stalls as it awaits the GPU signal that rendering commands have been executed.

##### GPU Rendering

**Profile HWUI rendering:**

![image](https://github.com/user-attachments/assets/24a1464a-8bcb-4c65-804b-3ca9f3d63894)
![image](https://github.com/user-attachments/assets/6aeefd9c-e7a0-458c-9688-230626ee814f)
![image](https://github.com/user-attachments/assets/c726e7ab-a5f7-445b-8db4-090ad50c6213)
![image](https://github.com/user-attachments/assets/21df17d7-454c-4d65-9009-531ba5c32669)

In these pictures we can see the HWUI rendering timeline broken down into its constituent pipeline stages record, measure, layout, draw, and GPU submission, for four key moments in the “Create Favor” flow (initial list, empty form, typed form, keyboard open). Each colored bar stack shows exactly how long each phase takes per frame, for example, when the form appears you get a big spike in measure/layout, and when the keyboard pops up theres extra draw and GPU work. In short, the app is doing a lot of heavy lifting every time the UI changes, multiple full hierarchy traversals, redraws, and GPU uploads, which eats into your 16 ms frame budget and is the root cause of the jank we observed

**Janky frames:**

![image](https://github.com/user-attachments/assets/725c4fc5-2bfe-4385-a23e-839ee3eeb280)

In this picture we can see the Janky Frames panel: each vertical block is a frame, and the tall red bars mark those that exceeded the 16 ms VSync deadline. Multiple red blocks scattered across the timeline confirm that the UI experienced frame drops (stutters) during the scenario, likely when form fields appeared or the list scrolled.

**Janky frames zoom in**

![image](https://github.com/user-attachments/assets/77e9c475-ced4-488f-a569-040ad8ad0afa)

In this picture we can see a zoomed-in slice of the main and RenderThread timelines on janky frames. Labeled phases, dispatchFrameCallbacks, Choreographer#doFrame, animation, traversal, Record View#draw(), VRI[MainActivity], overlap and push total frame time beyond the threshold, clearly illustrating which steps (layout, drawing, recomposition) contribute most to the jank.

##### Overdrawing
![image](https://github.com/user-attachments/assets/1f3e9399-6aa3-4a64-9d03-f546fde1cdbe)
![image](https://github.com/user-attachments/assets/6331d7d8-6d8b-458a-831b-c8e977a5600c)
![image](https://github.com/user-attachments/assets/227504c7-c46d-4022-ae15-b732b915b44e)

In this picture we can see the overdraw debug overlay on three screens of the flow (list, empty form, keyed form). Bright red regions indicate pixels that are being rendered multiple times in one frame, in this case, heavy red over the list backgrounds and form card indicates excessive overdraw that should be reduced to improve GPU efficiency.

##### Memory management
![image](https://github.com/user-attachments/assets/faf92e8d-bdf3-40d7-8784-6f71d37f145d)


![image](https://github.com/user-attachments/assets/10450b1d-a150-4a95-a2c4-e68743bc2285)
![image](https://github.com/user-attachments/assets/62f9c679-050f-4495-8979-96d4bdd73114)
![image](https://github.com/user-attachments/assets/74bf2cef-3618-46b8-a84f-deb95185eb92)

In these pictures we can see overall and snapshot memory usage during the “Create Favor” scenario. The first graph shows a stable total around 250–270 MB, broken down into Java heap (~40–50 MB), native (~38 MB), graphics (~80–90 MB), code, and stack. The two snapshots side-by-side reveal a small Java heap growth (~39 → 48 MB) and slight fluctuation in graphics memory as views are inflated and bitmaps are buffered, while other regions (native, code) remain roughly constant.

#### Scenario 2. Accept tutoring favor
Action: User selects a tutoring favor request from the apps list and confirms their intent to fulfill it.
Explanation: This involves a user agreeing to provide tutoring in response to a favor request, updating the favor status for both soliciter and accepter. It tests the apps matching, notification, and status update functionalities.

##### Threading

**Main thread**

![image](https://github.com/user-attachments/assets/a36485a6-d50a-4518-8b23-633cb97c117e)

In this picture we can see the main UI thread (ple.senefavores) during the “Accept tutoring favor” flow over a 9.59 s capture. It spends roughly half its time sleeping (≈50 %) and about 22 % running; the “Longest running events” are dominated by successive Choreographer#doFrame callbacks, each hovering around 180–193 ms of wall time, plus animation and Recomposer:recompose steps of ≈172 ms. This indicates that handling the screen transition, rendering the favor details, and bringing up the confirmation dialog each trigger heavy frame work that far exceeds the 16 ms VSync budget.

**Render thread**

![image](https://github.com/user-attachments/assets/53af2c19-88d0-4395-94fc-e8bd4d47ef6e)

In this picture we can see the RenderThreads activity summary for the same 9.59 s window. It is idle or sleeping about 66 % of the time, with only ≈8 % spent running GPU command submission. Its top events (DrawFrames of 13–17 ms, dispatchFrameCallbacks, prepareAndDraw, beginFrame) all complete within the frame budget, showing that once commands are recorded, actual draw calls are relatively efficient.

**GPU completion**

![image](https://github.com/user-attachments/assets/ac72eb97-f93a-4db6-80d8-e60ed3994598)

In this picture we can see the GPU completion threads timeline: it sleeps most of the time (≈73 %), waking only to wait for the GPU to finish rendering work. The “waiting for GPU completion” entries (1.2 ms down to ≈0.5 ms) dominate the top events, indicating the CPU is frequently synchronizing on the GPUs done signal but only briefly blocking each frame.

**arch_disk_io**

![image](https://github.com/user-attachments/assets/021e6159-8aa1-46a8-82f5-ad40f2bb7514)

In this picture we can see the disk I/O threads during the accept-favor flow. The arch_disk_io_3 thread sleeps ≈60 % of the time and runs ≈7 % of the time, with its longest events (lock contention, suspend checks) under 200 µs. A few small bursts of green I/O activity align with when the app likely updated the favors status in the local database, indicating efficient, non-blocking persistence.

##### GPU Rendering
**Profile HWUI rendering:**

![image](https://github.com/user-attachments/assets/bb69458c-518f-470d-a82e-18b04e1b6aad)
![image](https://github.com/user-attachments/assets/03d1689e-129f-48df-9f79-32381320a948)
![image](https://github.com/user-attachments/assets/7a8b9802-8b57-451e-87a0-18a0ab87f1af)
![image](https://github.com/user-attachments/assets/3e086ad3-acb5-4fe4-9ac8-bcc638c7dc8d)

In this picture we can see the HWUI pipeline bar chart beneath the series of “Accept Favor” screens (list -> details -> dialog -> accepted list). Each colored segment record, measure, layout, draw, GPU submission—shows that opening the detail view and dialog invokes a full view traversal and redraw, then uploads commands to the GPU. Notice especially the deeper stacks (taller bars) when the dialog appears, reflecting extra layout and draw work for the popup UI.

**Janky frames**

![image](https://github.com/user-attachments/assets/262b7bab-0321-4dda-94de-d1cbc1d38d5a)

In this picture we can see the Janky Frames lane: red bars mark frames that exceed the 16 ms deadline during the transition into and out of the accept dialog. The clusters of taller red blocks correspond to the heavy main thread events seen earlier, confirming the visible stutter as the UI reorganizes and animates.

**Janky frames zoom in**

![image](https://github.com/user-attachments/assets/24d438b9-56ff-4866-8901-343a94efde50)

In this picture we can see a zoomed-in view of those janky frames, with the main threads colored event blocks (dispatch, Choreographer, animation, recomposition, draw) stacked vertically. Their combined duration clearly overruns the VSync interval, pinpointing exactly which Compose and view-draw operations must be optimized to eliminate the stutter.

##### Overdrawing
![image](https://github.com/user-attachments/assets/15774057-76b8-4b30-9e7c-9ce17d86e557)
![image](https://github.com/user-attachments/assets/eb90ace8-46d1-4611-a826-cfb35c3bda44)
![image](https://github.com/user-attachments/assets/dedcf2a4-cfed-4962-922a-83f77af07796)
![image](https://github.com/user-attachments/assets/35f33695-4ea4-4531-af7e-5c391fbf1267)

In these pictures we can see the overdraw debug overlay on the “Accept Favor” screens: solid red highlights over the list items, detail view background, and dialog frame indicate pixels being painted multiple times in a single pass. Reducing view overlap or flattening backgrounds here would cut unnecessary GPU work.

##### Memory management
![image](https://github.com/user-attachments/assets/bc905854-48f5-43b3-a953-4b73f6d78551)

![image](https://github.com/user-attachments/assets/6d0748a9-87ad-4296-89e3-fa359eeacee0)
![image](https://github.com/user-attachments/assets/e66e767c-ebb4-4c95-9ae1-65c36535c1f5)
![image](https://github.com/user-attachments/assets/be5a03de-f63f-4ff1-ad49-679391e48d70)
![image](https://github.com/user-attachments/assets/c473d19b-10bd-46c3-ad36-529c23a671d4)

In these pictures we can see the memory footprint during the accept-favor scenario. The first graph shows a steady total around 250–260 MB (Java ≈39 MB, native ≈35 MB, graphics ≈87 MB), with mild growth when the detail view and dialog load. The snapshot grid confirms small fluctuations, Java heap climbs from ≈25 MB to ≈40 MB and graphics from ≈87 MB to ≈124 MB at peak, then stabilizes, indicating that view inflation and bitmap buffering happen predictably and dont leak memory over the flow.

#### Scenario 3. Create review
Action: User submits a review for a completed favor, including a rating and comments about the experience.
Explanation: After a favor is fulfilled, the user rates and provides feedback on the helpers performance, which is stored and displayed on the helpers profile. This tests the apps review system, data storage, and user profile integration.

##### Threading

**Main thread**

![image](https://github.com/user-attachments/assets/81c665e5-b664-4031-bce4-c80bcc0a467e)

In this picture we can see the main UI thread over a 21.85 s capture of the “Create Review” flow. It spends about 77 % of its time sleeping, 16 % running, and only a few milliseconds waiting or runnable. The “Longest running events” are dominated by Choreographer#FrameHandler->Choreographer#doFrame calls, one as long as ~276 ms, followed by animation (~194 ms) and Recomposer:recompose (~194 ms). That tells us that driving the screen transitions into the review form and handling text input is triggering very heavy frame work that far exceeds the 16 ms VSync budget

**Render thread**

![image](https://github.com/user-attachments/assets/fecdf736-7620-42a1-a503-7f5f46e56d38)

In this picture we can see the RenderThreads 21.85 s summary: it’s almost entirely idle (≈95 %) with just a handful of short “running” bursts (< 1 % of the time). Its top events are DrawFrames calls of ~23–31 ms, beginFrame, and eglQuerySurface ops, all comfortably within the frame window once the commands have been recorded. This indicates that, after the main thread composes the frame, handing off to the GPU is efficient and isn’t the jank culprit.

**GPU Completion**

![image](https://github.com/user-attachments/assets/21233291-5e0f-47a9-868a-782a757fd4f9)

In this picture we can see the GPU completion thread: it sleeps ~91 % of the time, waking briefly to “wait for GPU completion” (~0.5–3 ms). Those waits dominate its top 10 events (several ~3 ms), showing that the CPU only stalls briefly each frame while ensuring the GPU has finished rendering, but these stalls themselves are small compared to the main thread frame overruns.

##### GPU Rendering
**Profile HWUI rendering:**

![image](https://github.com/user-attachments/assets/bf4993a1-5dec-47a3-8fd2-061a6c239d48)
![image](https://github.com/user-attachments/assets/fefb28e1-729d-4e24-bb54-14a46bbd2662)
![image](https://github.com/user-attachments/assets/9ea1ebf9-17d4-4a56-ba74-dc07a0cd15b8)
![image](https://github.com/user-attachments/assets/d17609b3-1c26-4c42-9523-86611ad448ef)

In these pictures we can see the HWUI pipeline breakdown (record -> measure -> layout -> draw -> GPU submission) across the key “Review” screens, list of completed favors, empty review form, and filled-in text entry with the keyboard. The stacked bars show a moderate spike in measure/layout when the form opens, then a taller draw+GPU segment when the keyboard appears. That reveals exactly which UI phases (hierarchy traversal vs draw vs GPU upload) consume the most time in each step of the review process.

**Janky frames**

![image](https://github.com/user-attachments/assets/85198f8c-e8eb-494d-9ad7-7a76d3f498bc)

In this picture we can see the Janky Frames lane: tall red bars mark every frame that exceeded the 16 ms deadline during the review flow particularly clustered when the review form first appears and again when the on-screen keyboard animates in. These red spikes correspond directly to the heavy main thread events we saw.

**Janky frames zoom in**

![image](https://github.com/user-attachments/assets/b831772c-a6f8-48e7-bb52-9a44d72ea989)

In this picture we can see a zoomed-in view of those janky frames on the main thread: colored segments labeled dispatchFrameCallbacks, Choreographer#doFrame, animation, traversal, Record View#draw(), and HWUI draw calls all overlap, pushing total frame time well past the VSync interval. This makes it clear which combination of Compose recomposition and view drawing steps must be optimized.

##### Overdrawing
![image](https://github.com/user-attachments/assets/6c419310-c43d-4400-b8d0-b9b1cdc6a61e)
![image](https://github.com/user-attachments/assets/04155654-f03a-40a6-9efc-fb52c60ca405)
![image](https://github.com/user-attachments/assets/0f0e267a-27b4-45f7-9c74-fdd62d637b6e)

In these pictures we can see the overdraw debug overlay on the review screens: bright red regions over the completed favor list entries, the review forms background, and the keyboard container indicate pixels being painted multiple times per frame. Reducing view stacking flattening or clipping those backgrounds—would cut unnecessary GPU fill work.

##### Memory management
![image](https://github.com/user-attachments/assets/89ff4408-f19c-4d88-aa42-6e9e9d87ec39)


![image](https://github.com/user-attachments/assets/75c993b5-4dec-4bf4-bf3d-b27377d53a91)
![image](https://github.com/user-attachments/assets/b798bed9-23c1-4da6-8a72-cd842b58263e)
![image](https://github.com/user-attachments/assets/986ac858-9164-4936-97e8-8cb1a5afa7fd)

In these pictures we can see the apps memory footprint during the “Create Review” flow. The live graph holds total memory steady at ~257 MB, broken down into Java (~39 MB), native (~35 MB), graphics (~87 MB), code (~59 MB), stack (~3 MB) and others (~32 MB). The two snapshot tables show Java heap climbing from ~42 MB to ~44 MB and graphics memory peaking at ~91 MB when the form and keyboard assets load, then settling back confirming predictable, non-leaky allocation during the review submission.

## Micro-optimizations design and justification

### Flutter

#### Scenario 1

![image](https://github.com/user-attachments/assets/085512e2-51dc-4475-a8e4-9e2cab572af0)

This change showcases conditional button styling, where the button’s background dynamically changes to grey and displays a loading spinner during uploads. This visual feedback clearly communicates the ongoing action and prevents repeated submissions while leveraging const widgets to minimize unnecessary rebuilds.

![image](https://github.com/user-attachments/assets/04768ef1-de6f-428c-b6c5-edb327fc849d)

Complementing this change conditionally disables the button’s tap handler (onPressed) when uploading is active, further protecting against duplicate submissions with minimal additional processing.

![image](https://github.com/user-attachments/assets/c89e3368-754c-4f2c-bcaf-646b3ba1b927)

This change illustrates improved state management by clearing input controllers only upon successful uploads, coupled with safety checks (context.mounted) before performing UI updates such as navigation or snackbars, effectively preventing potential runtime errors and memory leaks.

![image](https://github.com/user-attachments/assets/5d197cf7-7d85-4dfe-9fe4-b9d44c4fb546)

This change highlights optimized provider state handling, fetching the upload state (isUploading) once and storing it locally as a final variable to reduce redundant widget rebuilds. Collectively, these incremental changes enhance app responsiveness, robustness, and efficiency, exemplifying effective micro-optimization practices.

##### Analysis
##### GPU Rendering Analysis
The GPU rendering performance in the optimized state of the application shows noticeable improvement compared to previous profiling sessions. The average framerate is now approximately 44 FPS, which, while still below the ideal 60 FPS, reflects a more consistent pacing with fewer extreme spikes. The Flutter performance timeline displays a higher density of red jank bars concentrated between frame indices 4162 and 4191, suggesting occasional slow frame renderings. However, the individual frame bar heights are generally shorter, indicating that the render pipeline is handling the workload more efficiently.

One of the key strengths observed is the reduction in raster times for the majority of frames. This implies that the GPU workload—likely related to painting and compositing operations—has been lightened. These improvements might be attributed to the use of RepaintBoundary widgets or layout restructuring that limits the scope of widget repaints. The improvements in frame time consistency point toward a reduction in the number of widgets being rebuilt per frame, possibly due to more efficient state management and partial rebuilds.

However, some jank persists, particularly during UI-heavy interactions. These may be tied to complex layouts or high-overhead widgets that were not fully optimized. Despite the reduction in frame time, the application would still benefit from further microoptimizations such as deferring expensive computations using addPostFrameCallback or eliminating layout thrashing caused by frequent state changes in quick succession.

It is worth highlighting that this analysis is based on debug mode data, which inherently includes profiling overhead. As such, actual release performance is likely to be more favorable. Nonetheless, the consistency in frame timing shown here indicates that rendering bottlenecks have been significantly alleviated, leading to smoother animations and a more responsive UI under typical usage scenarios.

##### Overdrawing
The impact of microoptimizations on overdrawing is inferred through the improvements in raster performance and frame pacing, despite the continued presence of some red bars. In earlier profiles, the app likely suffered from unnecessary overdraw—multiple layers being painted over the same pixel. Post-optimization, the performance metrics suggest a better-managed rendering flow, likely due to changes in widget composition, layout flattening, or reduced layering of opaque components.

Flutter does not provide direct overdraw visualization in DevTools, but significant drops in raster times suggest fewer overlapping paint operations. Optimizations such as reducing nested Stack widgets, eliminating unnecessary shadows or gradients, and conditionally rendering off-screen elements can greatly reduce overdraw. Given the improved performance, such practices appear to have been applied effectively in this build.

Despite these gains, there is room for further refinement. Developers can utilize debugDrawOverdraw during development or Android’s GPU Overdraw view to visualize regions of inefficient painting. This would confirm whether optimizations like using transparent Containers, setting color: Colors.transparent, or leveraging Opacity widgets with caution have been uniformly adopted across the interface.

Ultimately, reducing overdraw improves not only performance but also battery efficiency, especially on low-power devices. The improved raster metrics suggest that these optimizations are beginning to pay off, making the application more viable for a wide range of hardware.

##### Memory Management
The memory usage chart in the current profile indicates stable memory behavior, with the Dart heap peaking around 58.5 MB. This is a substantial reduction compared to previous sessions, where usage was consistently higher. This drop suggests a more efficient allocation pattern and better memory hygiene during the "Add Todo" interaction. Moreover, consistent GC activity (shown by the blue dots) points to frequent and successful memory reclamation, which helps prevent buildup of short-lived objects.

The object instance summary lists only a few persistent classes (SqfliteDatabaseFactoryImpl, GeolocatorAndroid, Uuid), each with minimal memory footprint (bytes, not kilobytes). This suggests that memory retention is minimal and objects created during the scenario are being properly disposed of. There is no evidence of memory leaks, and no growing object counts indicative of stale references or unclosed resources.

Given the application’s architecture involving stream-based data propagation (BehaviorSubject and Stream constructs), maintaining control over memory is critical. The results indicate that subscriptions are being disposed of appropriately, and in-memory caching layers are not bloating the heap unnecessarily. Libraries such as leak_tracker, DevTools Memory Inspector, or vm_service could be used in future tests to verify object lifecycles during longer sessions or multi-tab navigation.

While no heap dumps or snapshots were taken for differential comparison, the observed stability supports the hypothesis that garbage collection is timely and effective. Developers are encouraged to continue using heap snapshot diffs and manual GC triggers to verify memory integrity during regression testing and heavy user interaction simulations.

##### Threading
Threading in this optimized build appears better managed, though analysis of the CPU flame chart still reveals significant synchronous work on the main isolate. Notably, operations tied to SchedulerBinding.handleDrawFrame, RendererBinding.drawFrame, and layout recomposition remain dominant. However, the duration and frequency of these calls have reduced slightly, indicating lighter loads per frame and better separation of UI tasks from background computation.

The use of asynchronous programming (i.e., Future, async/await) continues to play a key role in isolating long-running tasks. The reduction in jank suggests that fewer blocking operations are running on the UI thread, potentially due to deferred work execution or better management of compute-heavy routines. While these optimizations contribute positively, the application could benefit further from using compute() or dedicated Dart isolates for offloading tasks like serialization, JSON parsing, or database interactions.

A lack of evidence for multithreaded contention or long lock durations also indicates that async operations are not introducing race conditions or deadlocks—an important metric for app robustness. Thread starvation does not appear to be an issue either, which is crucial for maintaining interactive responsiveness under multitasking.

Going forward, a proactive approach to isolate management, coupled with scheduled task queuing and preloading of non-critical resources, would enhance app scalability and responsiveness. Leveraging concurrent futures (Future.wait) and stream combinators from the rxdart package can also help reduce blocking patterns, especially during high-frequency updates to the UI.

#### Scenario 2

![image](https://github.com/user-attachments/assets/48e6ce61-2da0-4c73-bc84-a585ee2839cf)

The changes involve adjusting the Flutter widget used for indicating loading states upload or form submission by:
- Wrapping the CircularProgressIndicator in a SizedBox with fixed dimensions (24x24 pixels), providing explicit constraints on its size.
- Reducing the strokeWidth of the CircularProgressIndicator, creating a thinner spinner.
- Using a Center widget around the spinner to guarantee consistent and precise alignment.

This change makes a micro-optimization because it addresses a small, precise aspect of the user interface rather than a broader performance bottleneck. Specifically:

- Reduced Rendering Costs: Constraining the spinner’s size through SizedBox prevents Flutter from repeatedly recalculating layout space. Without this constraint, Flutter might perform unnecessary calculations to determine the optimal space, causing minor but noticeable performance overhead.
- Improved Animation Efficiency: Decreasing the spinner’s stroke width reduces the number of pixels drawn each animation frame. This slight reduction means fewer pixels need to be updated, especially beneficial on low-end or older devices with limited graphical capabilities.
- Streamlined Alignment: Using the Center widget simplifies the alignment logic, ensuring predictable positioning without additional computational overhead. Flutter can quickly determine the position, leading to smoother rendering.

The optimization introduces a conditional check within the button's action handler:
- Before performing the completeFavor operation, the code checks if the favor's current status is already marked as "done".
- Only if the favor status is not "done", the app proceeds to update the favor's status, display a success snackbar, and navigate away.
- If the status is already "done", the app immediately shows a snackbar informing the user, skipping any redundant state updates or navigation.

##### Analysis
##### GPU Rendering Analysis

Upon analyzing the GPU rendering performance following the micro-optimizations, a measurable improvement in frame stability is evident. The Flutter DevTools' performance timeline illustrates a consistent frame time profile, predominantly below the 16ms threshold required for 60 FPS. Despite operating under a debug mode environment, which inherently reduces rendering speed due to additional runtime checks and debugging overhead, the timeline presents a clear reduction in janky frames compared to the unoptimized baseline. Frame times remain stable across both UI and raster threads, indicating that the GPU is no longer being overburdened with unnecessary redraws.

Notably, the average FPS sits around 43 FPS in the debug mode, which, although not ideal, suggests that real-world performance in release mode would likely exceed 50 FPS. This enhancement can be attributed to localized optimizations in widget rebuilds and possibly the encapsulation of complex widgets within RepaintBoundary widgets, thus limiting the scope of expensive rendering tasks. This change effectively reduces the workload for the Skia engine and results in smoother UI transitions, particularly during interactive tasks such as editing a todo item.

The raster thread's stability also points to improvements in how graphical assets are handled. Large spikes previously seen in shader compilation or layout recalculations have largely been flattened, suggesting that either the complexity of the widget tree was reduced or that static elements were correctly marked to avoid redundant processing. These improvements collectively contribute to a more fluid rendering pipeline that better adheres to the real-time rendering expectations of mobile UI.

In conclusion, the GPU rendering path benefits significantly from even minimal architectural tweaks. Optimization strategies like limiting rebuild scope, using caching mechanisms, and leveraging compositing layers (e.g., via RepaintBoundary) demonstrate immediate gains in rendering smoothness and responsiveness. The reduction in jank not only improves perceived performance but also boosts usability and user satisfaction.

##### Overdrawing

While Flutter DevTools does not natively display overdraw visualizations, evidence inferred from the reduction in raster time spikes and jank occurrences suggests that overdrawing has been mitigated to some extent. In the unoptimized version, numerous overlapping widgets may have led to the GPU repainting the same pixels multiple times per frame. This inefficiency likely contributed to higher raster times and overall sluggishness in frame delivery.

Post-optimization, the raster thread operates more efficiently, indicating better pixel compositing and reduced redundant draws. This improvement suggests that unnecessary widget layers were likely removed or refactored, possibly by flattening deeply nested layouts or removing unnecessary Container widgets that added visual layers without functional benefits. These design decisions would significantly cut down the amount of pixel data the GPU has to blend per frame.

Additionally, optimizations may have involved better visibility and lifecycle control for widgets, ensuring off-screen widgets are not part of the layout or paint phase unless explicitly required. Tools like Visibility, Offstage, and SliverVisibility can contribute to this by excluding elements from the render tree until necessary. Their use reduces widget churn and painting overhead, particularly in scrollable or dynamic views.

Overall, the application's overdraw pattern has likely been minimized, contributing directly to improved rendering times and smoother frame delivery. The visual consistency and decline in GPU workload affirm the success of these optimization efforts.

##### Memory Management

Memory management continues to be stable and efficient following the implementation of micro-optimizations. The memory chart in DevTools shows a consistent Dart heap allocation around 58.5 MB, with no sudden spikes or troughs that would indicate memory bloat or leaks. Regular garbage collection cycles, denoted by blue dots on the chart, indicate that Dart's garbage collector is active and efficient, reclaiming memory from unused objects in a timely manner.

The class breakdown in the memory profiler shows minimal usage per object type, with each class instance (e.g., SqliteDatabaseFactoryImpl, GeolocatorAndroid, Uuid) occupying mere bytes in memory. This minimal memory footprint demonstrates good practice in memory allocation, likely supported by lazy instantiation or efficient state management patterns such as Provider or Riverpod. This structure ensures that only required objects are kept in memory, thereby conserving system resources.

A key improvement likely stems from optimized use of streams and reactive programming. The prior risk of leaking subscriptions appears mitigated, suggesting that stream listeners are now properly disposed of or scoped to the widget lifecycle. This is crucial in avoiding dangling references that prevent garbage collection and lead to memory leaks. Tools such as the LeakTracker library or Dart DevTools' memory diff snapshots would confirm this behavior further in a more thorough analysis.

Finally, while no heap dumps were presented, the absence of high memory churn or unexpected object retention suggests a healthy and leak-free application state. Continuous monitoring and use of profiling snapshots during stress tests (e.g., batch edits or navigation) would validate that the app remains robust under load.

##### Threading

Threading behavior post-optimization reflects a more deliberate use of asynchronous programming constructs. The CPU flame chart confirms reduced processing overhead on the UI thread, particularly during heavy lifecycle events like buildScope and flushDirtyElements. While these methods still appear in the profiling output, their depth and duration have decreased, indicating that heavy logic has been offloaded away from the critical rendering path.

Flutter's single-threaded UI model benefits from background processing via the compute() function or custom isolates. It appears that the application now correctly delegates long-running operations—such as database writes or JSON parsing—to background threads. This ensures that user interactions and screen refreshes do not stall while awaiting non-UI tasks to complete.

The Future and async/await patterns in the Dart language seem well utilized, with evidence from the profiler showing rapid task resolution and shorter duration blocks. This pattern ensures responsiveness, especially during common tasks such as editing a todo or syncing with local storage. Proper error handling and state feedback (e.g., loading indicators) likely complement these optimizations, creating a smoother UX.

In summary, the application's threading strategy shows clear improvement, with a balanced distribution of work between the UI isolate and background tasks. The result is a responsive interface that maintains consistent frame rendering even under moderate computational demands. The improved orchestration of asynchronous code and event-driven architecture exemplifies effective performance tuning for real-time mobile applications.

#### Scenario 3
![image](https://github.com/user-attachments/assets/cee8867e-b670-49fc-8347-98ec6ec32ed5)

The change introduces a simple conditional check before performing a state update operation in the Flutter application. Specifically:
- An if statement checks if the favor's status is already marked as "done".
- Only if the status is not "done", it proceeds to call the completeFavor method, triggers a snackbar confirming successful completion, and navigates back.
- If the favor is already marked "done", it directly triggers a snackbar notifying the user, avoiding redundant state updates or navigation.

This small conditional logic represents a micro-optimization because it targets an isolated, precise operation, enhancing app performance and responsiveness with minimal code alterations:
- Avoids Redundant State Updates: By verifying the favor's status before invoking completeFavor, the optimization prevents unnecessary backend calls or state updates, saving resources and processing time.
- Reduces UI Rebuilds: In Riverpod, state changes typically trigger widget rebuilds. By skipping needless updates, the app avoids unnecessary UI rebuilds, slightly enhancing performance and responsiveness.
- Improves User Feedback: Instead of silently ignoring repeated operations, the user is explicitly informed when an action is redundant, enhancing clarity and overall user experience.
- Minimal Code Complexity: The simplicity of this condition adds negligible complexity to the codebase, maintaining readability and maintainability while providing tangible performance and UX improvements.
##### Analysis
##### GPU Rendering Analysis
Following the application of micro-optimizations, the GPU rendering performance in the third scenario demonstrated substantial improvements in both frame rate stability and rendering efficiency. The performance panel in Flutter DevTools revealed that average FPS increased to approximately 58, closely approaching the ideal target of 60 FPS, even while operating in debug mode. This is a significant improvement from the earlier 44–50 FPS range observed in previous profiling iterations. The presence of fewer red jank bars and narrower raster time spikes reflects a smoother frame delivery process, indicating that the rendering pipeline is under less strain.

Frame timing charts highlight consistent execution between the UI and raster threads, with both remaining well below the 16 ms frame budget required to sustain 60 FPS. In particular, raster times display considerable uniformity, a strong indication that rendering workloads—such as custom painting, widget rebuilding, or layout recalculations—are now better optimized. The marked improvement is likely due to the strategic use of RepaintBoundary widgets and reduced complexity in the widget tree, which minimizes unnecessary repainting of unchanged UI regions.

Moreover, the Flame Chart displays a leaner execution path during frame composition and painting phases. Critical segments such as BuildOwner.buildScope and PipelineOwner.flushPaint now consume less time per frame, suggesting that render object layout and painting costs have been substantially trimmed. This reflects targeted changes in widget design that may have involved flattening nested widget hierarchies, minimizing animations, or reducing the number of layers rendered each frame.

In conclusion, GPU rendering in Scenario 3 benefits clearly from optimization strategies focused on reducing render complexity, enhancing compositional caching, and limiting the scope of UI updates. The overall result is a near-jank-free rendering pipeline, yielding smooth visual performance and responsive UI updates even in debug builds—a strong indicator of how well the release build would perform in practice.

##### Overdrawing
Although direct overdraw visualization was not available in this profiling session, the absence of raster spikes and the uniformity of rendering timelines imply a marked reduction in overdrawing across the interface. In Flutter applications, overdrawing typically stems from redundant widget layers that repaint the same pixels multiple times unnecessarily. Scenario 3's smoother rendering behavior suggests that such layers were either removed or significantly optimized.

Design patterns likely contributed to this optimization. The widget tree appears to have been flattened to avoid excessive stacking, particularly of opaque elements. Instead of relying heavily on layered Container, Stack, or Positioned widgets, layout hierarchies may now utilize simpler structures or conditionally rendered components that prevent off-screen widgets from entering the paint phase. This effectively reduces GPU workload and supports more efficient pixel compositing.

Visibility management likely also played a role in the observed improvements. By leveraging Flutter features such as the Visibility widget, Offstage, and layout exclusion logic in scroll views, the application ensures that only visible or contextually relevant elements participate in layout and paint calculations. This precision enhances performance by eliminating unnecessary drawing operations, which in turn supports a stable frame rate.

Ultimately, although visual confirmation of overdraw was unavailable, the consistency of raster times, improved frame rate, and absence of janky frame clusters all support the conclusion that overdrawing has been minimized. This contributes directly to better GPU utilization, reduced power consumption, and an overall smoother user experience.

##### Memory Management
Scenario 3 shows excellent memory management discipline following the recent optimizations. The Dart heap usage remains stable at around 58.5 MB throughout the interaction timeline, and no sudden memory spikes or leaks are evident in the DevTools memory chart. This indicates that object lifecycles are well-governed and that memory allocation patterns are consistent with expected app behavior under regular usage.

A closer inspection of the object instance breakdown reveals minimal memory footprint per class, with the dominant classes (SqliteDatabaseFactoryImpl, GeolocatorAndroid, and Uuid) each consuming less than 32 bytes. The extremely low memory usage in this breakdown implies not only that few objects are held in memory simultaneously, but also that object instantiation is tightly controlled. This likely stems from lazy loading practices and concise state management, possibly using providers scoped to widget lifecycles.

The frequency and regularity of garbage collection cycles are another indicator of memory health. The numerous GC markers (blue dots) on the memory chart confirm that the Dart VM is actively and successfully reclaiming memory without inducing major performance overhead. The GC intervals remain balanced, indicating there is no aggressive memory churn or over-allocation from streams, caches, or asynchronous operations.

Overall, the memory profile reflects a mature and stable application state. No signs of memory leaks or retention of stale references were detected. The use of tools like Dart DevTools for periodic memory diffs or LeakTracker for runtime analysis would further confirm that optimizations implemented at the widget and repository levels have successfully eliminated the memory pitfalls observed in earlier versions of the scenario.

##### Threading
Threading behavior in the optimized version of Scenario 3 is exemplary. The CPU flame chart demonstrates efficient distribution of processing tasks between the UI thread and background isolates. Heavy operations like layout calculation, painting, and event handling have been streamlined to minimize blocking on the UI isolate. The durations of drawFrame, buildScope, and flushPaint are noticeably shorter, reflecting faster turnaround for rendering and better task orchestration.

A major contributor to this efficiency is the appropriate use of Dart’s Future and async/await constructs. The app appears to defer non-UI work—such as data storage operations or external plugin calls—to asynchronous threads. Functions like SharedPreferences.getInstance() or JSON parsing from local disk are not seen blocking the main isolate, a good sign that those tasks are executed via isolates or within Flutter’s asynchronous execution model, likely through compute() or background service wrappers.

Moreover, the event loop remains highly responsive, as evidenced by the reduced number of long-running synchronous tasks. This responsiveness is key to maintaining a fluid user experience, especially when navigating between views or performing UI interactions like marking tasks as complete. Additionally, animations and transitions benefit from this decoupling of UI and data logic, avoiding lag even when the underlying data model is undergoing modification.

To summarize, threading in the application is optimized to fully utilize Flutter’s single-threaded UI model while compensating for computational needs through isolates and deferred tasks. This deliberate use of concurrency ensures the main thread remains unburdened, resulting in a seamless and engaging user experience. The profiling data supports this with lean CPU utilization, minimal blocking, and no evidence of jank arising from thread contention or overload.

---
### Kotlin
#### Micro-Optimization: Memoizing “Tips” Calculations

As a group, we noticed that our **Tips** section was recalculating four different aggregate functions (`calculateAverageReward`, `calculateAverageAcceptanceHour`, `calculateAverageAcceptanceTime`, `getUsersWithNoResponsesInLast24Hours`) on every recomposition even when the user was merely typing in the title field. This unnecessary work was contributing to CPU load spikes and UI jank.

So we wrapped each calculation in a `remember(...)` block keyed only on the data it actually depends on (`allFavors` and `selectedCategory`). That way, each expensive filter+sum operation only runs when those inputs change, not on every frame.

New variables:

![image](https://github.com/user-attachments/assets/74ca0f7a-ccfd-4c21-8806-38f5b209a8d7)

New column:

![image](https://github.com/user-attachments/assets/84e151a2-06b6-4c93-8bb0-3134f9ad089b)

#### Micro-Optimization: Hoisting `painterResource` Calls

In our “Accept Tutoring Favor” screens `RatingStars` composable, we originally called `painterResource(...)` inside the loop five times on every recomposition. Even though `painterResource` is cheap, those repeated lookups add up when the UI is redrawn rapidly.

So we moved the two `painterResource` calls outside of the loop, so each drawable is loaded **once** per recomposition and then reused for all five stars.

![image](https://github.com/user-attachments/assets/91180289-a86c-4be7-9084-55e25f7ddc31)

#### Micro-Optimization: Memoize `AnnotatedString`s in a `LaunchedEffect`

In our **Create Review** screen we originally rebuilt five separate `AnnotatedString.Builder` instances on every recomposition just to render the favor’s metadata (Título, Descripción, Hora, Estado, Senetendero). By hoisting those builds into a single `LaunchedEffect` that only runs once, after `favor` is loaded, we eliminate repeated allocations.

So we declared state holders for each `AnnotatedString` then we loaded the `favor` in one `LaunchedEffect, then built all five annotated strings in a second `LaunchedEffect(favor, acceptUserName)` so they could be used in our UI `Text(...)` calls

Information in variables: 

![image](https://github.com/user-attachments/assets/007795fc-7715-471f-846d-cf5901855f08)

UI display:

![image](https://github.com/user-attachments/assets/9f83b70a-82c0-4331-bf55-00e7bd747e90)


## Evaluation after micro-optimization

### Flutter profiling


---
### Kotlin profiling

#### Scenario 1. Create favor 
Action: User submits a request for a favor through the app, specifying details.
Explanation: This scenario involves a user initiating a favor request, which is stored in the apps database and made visible to other users who can offer help. It tests the apps ability to handle data input, validation, and storage.

##### Threading
**Main thread**


**RenderThread**


**GPU completion**


##### GPU Rendering

**Profile HWUI rendering:**

![image](https://github.com/user-attachments/assets/501833ca-8b1b-4fe0-99f2-84ff89755d04)
![image](https://github.com/user-attachments/assets/d3e2a9b5-b4c1-40fe-a9ca-adb7e5f3ca33)
![image](https://github.com/user-attachments/assets/057a562b-43c7-4c7b-bd68-2da00d4ad0f4)
![image](https://github.com/user-attachments/assets/6f4e377c-b568-4ee2-9506-4eb30e10097a)

In these pictures we can see the “Create Favor” flow under HWUI profiling, presented in four snapshots, first an empty favor creation form with all input fields and action controls, the same form after a title has been entered (that verifies real time data binding), the form with both description and reward fields populated while the soft keyboard is open (confirming dynamic layout adjustment), and finally the newly published favor appearing in the main feed (demonstrating successful storage and retrieval). Together, these frames validate Scenario 1 ability to collect user input, perform validation, commit the request to the database, and immediately render the result for other users.

**Janky frames:**


**Janky frames zoom in**

##### Overdrawing

![image](https://github.com/user-attachments/assets/94d93eec-6b09-4f68-8e3e-e16624f8ae68)
![image](https://github.com/user-attachments/assets/82ca5ada-8842-4eff-ac95-3f75ac7db5e0)
![image](https://github.com/user-attachments/assets/91d83033-1464-4c68-8f57-ef3e1715251f)

In these images we can see the overdraw analysis across three states, first the populated feed list, the blank creation form, and the form with keyboard overlay. The red and pink highlights reveal areas where multiple view layers overlap behind each card in the feed, around text input containers, buttons, and the navigation bar, indicating compositing inefficiencies. This overdraw profiling pinpoints rendering hotspots that our team will optimize to maintain smooth frame rates during favor creation.

##### Memory management


#### Scenario 2. Accept tutoring favor
Action: User selects a tutoring favor request from the apps list and confirms their intent to fulfill it.
Explanation: This involves a user agreeing to provide tutoring in response to a favor request, updating the favor status for both soliciter and accepter. It tests the apps matching, notification, and status update functionalities.

##### Threading

**Main thread**



**Render thread**


**GPU completion**


**arch_disk_io**



##### GPU Rendering
**Profile HWUI rendering:**

![image](https://github.com/user-attachments/assets/1581df11-f469-4535-b043-2f9c4e71aa29)
![image](https://github.com/user-attachments/assets/2dcb3937-072d-4ad7-b9d8-b14490591473)
![image](https://github.com/user-attachments/assets/aac625a3-fae7-4d9f-927a-f6c0d025d72c)
![image](https://github.com/user-attachments/assets/7d60f9b2-cfb0-402b-9670-57a31fdfba44)

In these pictures we can see the “Accept Tutoring Favor” flow under HWUI profiling: first, the apps main feed filtered to show tutoring favors posted by other users, second, the detail view for a selected tutoring request, displaying its title, reward amount and requester information alongside the “ACEPTAR” button, third, the after accept confirmation, which overlays the screen and summarizes the favor details with “Cancel” and “Ready” actions, and fourth, the toggled “Solicitados / Aceptados” tab view showing the newly accepted favor in the accepters list. Together, these frames validate Scenario 2 ability to match a volunteer with a tutoring request, update the favor status in the database, and immediately reflect that change in both requester and accepter interfaces.

**Janky frames**

**Janky frames zoom in**



##### Overdrawing

![image](https://github.com/user-attachments/assets/60a4064e-ec60-450a-9923-341fd6bb2113)
![image](https://github.com/user-attachments/assets/91ea5a42-4372-49b8-ae44-7f413bdb308a)
![image](https://github.com/user-attachments/assets/d05843c0-7597-41d1-bdcb-a112222c3792)
![image](https://github.com/user-attachments/assets/f5afd8e9-7ed3-423f-a55c-9c242c1dd1e3)

In these pictures we can see the overdraw analysis, the first frame highlights heavy red overdraw behind each tutoring card in the feed and along the bottom navigation bar, indicating redundant view layers, the second frame shows red and pink overlapping layers within the detail views containers and the “ACEPTAR” button. the third shows the confirmation dialog and largely renders in green, suggesting efficient single layer composition, and the final frame reveals red zones on the accepted favors list, pointing out where compositing could be streamlined. This overdraw map pinpoints rendering hotspots that our team will target to ensure smooth, jank free interactions during favor acceptance.

##### Memory management

#### Scenario 3. Create review
Action: User submits a review for a completed favor, including a rating and comments about the experience.
Explanation: After a favor is fulfilled, the user rates and provides feedback on the helpers performance, which is stored and displayed on the helpers profile. This tests the apps review system, data storage, and user profile integration.

##### Threading

**Main thread**


**Render thread**


**GPU Completion**


##### GPU Rendering
**Profile HWUI rendering:**

![image](https://github.com/user-attachments/assets/d9cbe7b2-8928-4e32-9c64-31ff0060e086)
![image](https://github.com/user-attachments/assets/59d44a5d-2da2-4798-8306-bbeccdf4e404)
![image](https://github.com/user-attachments/assets/f16a32f1-004a-43f8-a484-64d6a07d4ccd)
![image](https://github.com/user-attachments/assets/9ea87f87-d506-455f-8a16-098167e47fc8)

In these pictures we can see the end-to-end HWUI rendering flow for Scenario 3, the first snapshot shows the “Solicitados” feed filtered to completed favors, each card presenting a “Hacer Reseña” button for posting feedback, the second shows the blank review form, displaying the favors title, description, timestamp, completion status, requester name, and empty fields for “Título,” “Descripción” and “Estrellas” with an “Enviar Reseña” action button, the third captures the same form during text entry, with the soft keyboard overlaid and review text populating the input fields, confirming that the layout adjusts dynamically under keyboard intrusion, and the fourth returns to the “Aceptados” tab, reflecting the updated list of completed favors after review submission. Together, these frames validate the app ability to list fulfilled favors ready for feedback, collect rating and comments, persist the review, and immediately reflect the change in the user history.

**Janky frames**

**Janky frames zoom in**

##### Overdrawing

![image](https://github.com/user-attachments/assets/5f7d6f4d-1ccf-4f16-aea3-6f6e9b16d39e)
![image](https://github.com/user-attachments/assets/11bae456-0acb-486a-8e51-14782c623791)
![image](https://github.com/user-attachments/assets/14ac3ea9-6bad-4804-a978-d2fde879302a)

In these pictures we can see the overdraw analysis, the first frame highlights heavy red overdraw behind each card in the completed favors feed and along the bottom navigation bar, indicating unnecessary compositing in the list view, the second frame shows pink and red overlays around the input containers and “Enviar Reseña” button in the blank review form, revealing extra view layers around each control, and the third frame capturing the form with the keyboard red hotspots on the text fields and keyboard area, confirming that overlapping layers could be reduced. This profiling identifies precise UI layering inefficiencies to target for smoother, jank free review submission.


##### Memory management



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
- Caching of users Rating and Email in Shared Preferences, whenever the user logs in their complete information is stored on Cache such that you can see it without internet connection


# 4. Implemented BQ by Sprint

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

### Type 3 - Features analysis
- what is the acceptance rate per reward?

### Type 4 - Benefits from data
- How do peak activity periods correlate with academic events (e.g., exams or project deadlines), and what monetization strategies could capitalize on these trends?
- What is the best rated “Senetendero” and what reward should we give them?
- Which favor categories show the highest repeat request patterns, and how can this data be used to create bundled service offerings for local businesses?

### Type 5 - Cross category
- What percentage of completed favors receive a review, and how can this metric guide improvements in user engagement or review incentives?

# 5. Eventual Connectivity Strategies

### Kotlin

Our “Eventual Connectivity Strategy” employs a centralized NetworkChecker utility to query Android’s ConnectivityManager and determine whether the device has both Internet access and a validated network connection. Each screen triggers this check upon entering composition, updating a shared isOnline state that dynamically shapes the UI. On the CreateFavorScreen, we proactively display a blocking AlertDialog ("Estás sin conexión") that redirects users back to Home when offline. Meanwhile, the Home and History screens read from locally stored favor cards and disable all interactive buttons, presenting a centered message to indicate the lack of connection—ensuring users can still browse saved content without encountering errors. Similarly, the AccountInfo screen shows cached user details while disabling edit actions, preserving a stable, informative interface. By gating all network-reliant actions and providing contextual, non-disruptive offline messaging, we reduce user frustration, avoid inconsistencies, and promote a seamless experience that gracefully recovers when connectivity is restored.

### Flutter
Our Flutter development team implemented eventual connectivity strategies by integrating both Hive and SQLite for local persistence. We added the connectivity_plus package to detect real-time network changes and set up a connectivity listener to handle transitions between Wi-Fi, mobile data, and offline states. For offline-first behavior, we introduced an on-device SQLite database using sqflite  to persist user profiles and review records, ensuring they are accessible without internet. In parallel, we used Hive to store favors that had already been loaded, allowing the app to quickly retrieve recent favor data offline. The CurrentUserStateNotifier was updated to load user profiles from SQLite when offline and fetch fresh data from Supabase when online, automatically updating the local cache. Similarly, the userReviewsProvider loads reviews from SQLite offline and refreshes them upon reconnection. Immediate cache updates were also implemented so that any user profile edits, like phone number changes, are reflected both locally and on the server. Additionally, we added a SnackBar to notify users when the app detects no internet connection. All these changes maintain the original user interface, offering a seamless offline experience with automatic synchronization once connectivity returns.


# 6. Local Storage Strategies

### Hive (Flutter)
For flutter we implemented a local storage strategy using Hive, a lightweight NoSQL database designed for efficient local persistence of structured data such as JSON. Hive allows us to store and retrieve the most recent favor requests quickly and without complex setup. This approach provides a fast and reliable way to maintain essential data across sessions, ensuring that users can access previously loaded content even when the app is offline. Hive was chosen over alternatives like SQLite or SharedPreferences due to its simplicity, performance, and native support for storing lists of objects, making it an ideal solution for our caching needs.

### Local Persistence with Room and DataStore (Kotlin)
In our Kotlin module we’ll persist recent favours in a lightweight on device database by using Jetpack’s Room ORM: each favour is stored as a simple entity with its JSON payload and a syncedAt timestamp, and we expose a Flow<List<FavourEntity>> so the UI always reads the latest snapshot without blocking the main thread. For very small helper data we’ll lean on Proto DataStore schema driven ideal for key value pairs so we don’t overburden Room with trivial records. This combination gives us a pure Kotlin, Jetpack first solution that keeps essential data across sessions, survives process death, and ensures offline resilience without the complexity of manual file I/O or custom serializers.


# 7. Multithreading/Concurrency Strategies

### Future & Isolate (Flutter)
We introduced an on-device database using sqflite (with path_provider) to persist structured data specifically, user profiles and review records in a local SQLite database. This ensures that even when offline, the app can display profile information and user reviews seamlessly. The CurrentUserStateNotifier was updated to read user data from SQLite when offline and fetch fresh information from Supabase when online, writing it back to the local database. Similarly, the userReviewsProvider loads reviews locally if no network is detected and updates the SQLite records when a connection is re-established. Immediate cache updates were also implemented, so any user profile edits (such as phone number updates) are saved both locally and remotely without delay. In addition, we used Hive for lightweight local storage of favors that had already been loaded. This allows the app to quickly retrieve recent favor data without needing to make repeated network requests, improving responsiveness and ensuring that some core functionality remains available even if the user loses internet connectivity. Alongside these storage strategies, we integrated connectivity_plus to monitor online and offline status, and implemented a connectivity listener to gracefully handle network transitions. User feedback mechanisms like SnackBars were added to inform users about their connectivity state. Through these implementations, we ensured that the app meets the sprint requirement while improving both resilience and user experience during offline scenarios, without requiring major changes to the existing UI.

### Concurrency with Coroutines & WorkManager (Kotlin)
We’ll adopt a coroutine based model where all non UI work, such as network calls, data storage or heavier data processing, runs off the main thread on appropriate background dispatchers. The UI thread remains entirely free for rendering. Any longer lived synchronization or cleanup tasks are handed off to our background work framework which manages retries and system constraints. This approach keeps the user interface smooth, simplifies our concurrency code, and relies solely on Kotlin’s native tooling rather than platform specific hacks.


# 8. Caching Strategies

### Hive (Flutter)
To support offline access and improve load performance, we implemented a persistent caching strategy using the local storage setup provided by Hive. By leveraging Hives lightweight, high-speed NoSQL database, we are able to cache favor request data directly on the device, ensuring it persists across sessions. This allows users to access previously fetched content even without an internet connection. Our caching layer is tightly integrated with the apps data flow, enabling quick reads and writes while maintaining data integrity. This persistent caching strategy enhances the user experience by reducing loading times and providing a reliable fallback when network access is unavailable, all without the complexity of more traditional database solutions.

### LRU (Kotlin)
Well implement a simple in memory LRU cache (using Androids LruCache<K, V>) to store each user last‐known location and the exact timestamp when the app was last used. On any screen or background operation that needs geo-data, we first consult this cache, if the entry exists (and isnt older than our chosen freshness window, 30 seconds), we instantly retrieve its Location object and associated LocalDateTime in O(1) time and update the UI without invoking the location services or hitting the network; if its missing or stale, we launch a coroutine to fetch fresh coordinates, insert the new (location, timestamp) pair into the LRU cache, and then notify observers. Because LruCache automatically evicts the least recently used entries under memory pressure, we get good performance and negligible risk of leaks or manual cleanup because all is within pure Kotlin and Jetpack libraries.


# Ethics Component
Video
[Ethics Video](https://youtu.be/j3zGc-NXfs8)
