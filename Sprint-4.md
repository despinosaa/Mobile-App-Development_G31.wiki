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

### Fluter profiling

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

##### 1. GPU Rendering Analysis
From the Performance tab, the rendered graphs indicate consistent UI thread activity with heavy jank. Specifically, you’re averaging around 50 FPS, significantly below the ideal 60 FPS. Several bars exceed the 16 ms frame time budget (red bars), meaning the app struggles to render frames on time. This is especially prominent between frame indexes 137 to 160, where the Frame Time (Raster) and Frame Time (UI) spike together — suggesting that the GPU and UI thread are both struggling under load.

This kind of rendering lag often points to expensive widget builds or complicated painting operations, especially when they coincide with frequent user interaction (e.g., scrolling, animations, or dynamic layout updates). The high raster time implies that the rendering pipeline is bogged down with drawing operations, possibly caused by large images, gradients, shadows, or layers being redrawn unnecessarily each frame.

It is also important to note that this profiling is done in debug mode, as clearly indicated by the yellow warning at the top of each panel. Debug builds are inherently slower due to lack of compiler optimizations and extra diagnostics overhead. However, even in debug mode, this amount of jank is concerning, and would likely still reflect performance challenges in release mode—just slightly less severe.

One mitigation strategy here is to leverage RepaintBoundary widgets around parts of your UI that do not change frequently. This allows Flutter’s rendering engine to cache and reuse previously rendered content, significantly reducing the GPU load. If you're animating or rebuilding large UI sections, isolating them in this way can dramatically cut down on the work the GPU must do each frame.

##### 2. Overdrawing
While Flutter DevTools currently does not provide a direct visual overdraw heatmap, we can infer overdrawing issues from the patterns in your performance data — particularly the frame drops during UI-heavy interactions. Overdrawing typically occurs when widgets with opaque backgrounds are stacked without proper clipping or visibility control. In your case, raster time spikes suggest the GPU is repainting the same screen pixels multiple times per frame, even when only parts of the screen change.

Common culprits for overdraw in Flutter apps include deeply nested Stack widgets, Container layers with backgrounds or shadows, and layout constructs like ListView.builder where off-screen elements still undergo layout computation. Based on the jank profile shown, your application likely features dynamic lists or animations where full redraws are happening instead of partial diffs, which is unnecessary and inefficient.

To validate this further, consider enabling Flutter's built-in overdraw diagnostic using the debugDrawOverdraw setting in the Flutter framework, or using Android’s “Show GPU Overdraw” option in developer settings. This will provide a real-time overlay to help identify where overdrawing is happening on screen.

Optimizations should focus on flattening widget trees where possible, replacing opaque containers with transparent ones when backgrounds aren't needed, and deferring building widgets that are not visible on screen. Leveraging Visibility widgets or using Offstage/Opacity smartly can help reduce unnecessary paints and save GPU resources.

##### 3. Memory Management
Memory profiling shows a total Dart heap size of around 118.2 MB, which is reasonable and stable for a Flutter application with multiple reactive streams and user interactions. The Memory tab presents multiple regular GC events (blue dots), indicating that the Dart VM is actively reclaiming unused memory. This is a positive sign, suggesting your application is managing short-lived objects well, and there are no signs of memory leaks or uncollected garbage lingering over time.

The instance table shows a variety of lightweight model classes (FavorModel, Push, Binding, etc.) that occupy minimal heap space. The largest class by instance count is FavorModel, but even at 100 instances, it consumes only 6.3 KB of memory. No class dominates the heap, and no sudden jumps in memory allocation are observed. This reinforces that the memory footprint is both stable and efficiently managed across frames and user interactions.

However, since your app uses reactive streams and in-memory data layers (via BehaviorSubject and custom stream handling), it's crucial to ensure subscriptions are properly disposed of. Leaking stream subscriptions — especially from long-lived widgets or view models — is one of the most common causes of memory leaks in Flutter apps. Using the LeakTracker package can help verify that these objects are being garbage collected after use.

Lastly, while no heap dumps or suspicious allocations are shown here, it’s worth running heap snapshot diffs before and after navigation or intense interaction (e.g., editing, image uploading). This can expose retained objects or unexpected references that don’t get cleared. Even in the absence of visible issues, preventative diagnostics like these can ensure the app scales well under heavy use.

##### 4. Threading
Threading and asynchronous execution appear to be implemented properly based on both code and profiler behavior. Your app utilizes Future-based operations extensively — for example, when reading/writing from disk with SharedPreferences, or updating the state of a todo. These operations are non-blocking and help maintain UI responsiveness by offloading work from the main thread.

In the CPU flame chart, however, we observe prolonged activity in the drawFrame, handleDrawFrame, and performRebuild phases. This means the UI thread is still doing too much work during build/render cycles. While this isn't a direct threading failure, it’s an indication that too much work is happening synchronously in the build phase, rather than being deferred or optimized. This affects frame pacing and can introduce jank during interaction-heavy tasks.

Flutter runs user code mostly on the main isolate (UI thread), with separate isolate support available via compute() or manually created Isolates. In your app’s case, long-running or expensive operations like list serialization, image processing, or batch updates could benefit from being offloaded to a background isolate. This would free up the main thread and reduce visual stalls during interaction.

Overall, your use of asynchronous architecture is a core strength — the app avoids main-thread locks and efficiently handles user-driven events. However, optimizing rebuild depth, limiting scope of synchronous operations, and moving non-UI logic to background threads would significantly improve smoothness and scalability.


#### Scenario 2. Accept Favor
Action: User submits a request for a favor through the app, specifying details.
Explanation: This scenario involves a user initiating a favor request, which is stored in the apps database and made visible to other users who can offer help. It tests the apps ability to handle data input, validation, and storage.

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


#### Scenario 3. Marked Favor As Done
Action: User submits a request for a favor through the app, specifying details.
Explanation: This scenario involves a user initiating a favor request, which is stored in the apps database and made visible to other users who can offer help. It tests the apps ability to handle data input, validation, and storage.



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

# Micro-Optimization: Memoizing “Tips” Calculations

As a group, we noticed that our **Tips** section was recalculating four different aggregate functions (`calculateAverageReward`, `calculateAverageAcceptanceHour`, `calculateAverageAcceptanceTime`, `getUsersWithNoResponsesInLast24Hours`) on every recomposition even when the user was merely typing in the title field. This unnecessary work was contributing to CPU load spikes and UI jank.

So we wrapped each calculation in a `remember(...)` block keyed only on the data it actually depends on (`allFavors` and `selectedCategory`). That way, each expensive filter+sum operation only runs when those inputs change, not on every frame.

New variables:

![image](https://github.com/user-attachments/assets/74ca0f7a-ccfd-4c21-8806-38f5b209a8d7)

New column:

![image](https://github.com/user-attachments/assets/84e151a2-06b6-4c93-8bb0-3134f9ad089b)

# Micro-Optimization: Hoisting `painterResource` Calls

In our “Accept Tutoring Favor” screens `RatingStars` composable, we originally called `painterResource(...)` inside the loop five times on every recomposition. Even though `painterResource` is cheap, those repeated lookups add up when the UI is redrawn rapidly.

So we moved the two `painterResource` calls outside of the loop, so each drawable is loaded **once** per recomposition and then reused for all five stars.

![image](https://github.com/user-attachments/assets/91180289-a86c-4be7-9084-55e25f7ddc31)

# Micro-Optimization: Memoize `AnnotatedString`s in a `LaunchedEffect`

In our **Create Review** screen we originally rebuilt five separate `AnnotatedString.Builder` instances on every recomposition just to render the favor’s metadata (Título, Descripción, Hora, Estado, Senetendero). By hoisting those builds into a single `LaunchedEffect` that only runs once, after `favor` is loaded, we eliminate repeated allocations.

So we declared state holders for each `AnnotatedString` then we loaded the `favor` in one `LaunchedEffect, then built all five annotated strings in a second `LaunchedEffect(favor, acceptUserName)` so they could be used in our UI `Text(...)` calls

Information in variables: 

![image](https://github.com/user-attachments/assets/007795fc-7715-471f-846d-cf5901855f08)

UI display:

![image](https://github.com/user-attachments/assets/9f83b70a-82c0-4331-bf55-00e7bd747e90)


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

Our “Eventual Connectivity Strategy” uses a single NetworkChecker utility to probe Android’s ConnectivityManager and determine whether the device has both Internet and validated network capabilities. Each screen performs this check as soon as it enters composition, updating an isOnline state that drives the UI: on the CreateFavorScreen, we immediately present a blocking AlertDialog (“Estás sin conexión”) that routes users back to Home if they’re offline, while on the Home and History screens we render a centered message informing the user of their disconnected status. By gating all network-dependent actions on this flag and by surfacing clear, context appropriate messaging when offline, we prevent failed requests, maintaining a consistent experience, and guiding the user toward reconnecting or retrying once connectivity is restored.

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

