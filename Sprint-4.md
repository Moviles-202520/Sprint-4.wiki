# 1. Value Proposition

Our application addresses a core problem in modern digital news consumption: users often face polarized content, opaque ranking systems, and credibility assessments imposed by external algorithms or editorial teams. These systems limit user agency and may distort how information is interpreted.

Our value proposition is to democratize news interpretation by empowering users to collaboratively evaluate, rate, and understand information. Users become active participants—rather than passive recipients—in shaping how news articles gain relevance and credibility within the platform.

Unlike traditional platforms where rankings and credibility scores are predetermined, our app enables users to:

- Rate news articles based on perceived reliability.
- Comment, debate, and elevate community insights.
- Build their own understanding through direct interaction.

This approach creates a transparent, community-generated ecosystem of information, where the value of content emerges from collective perception rather than imposed algorithms.

The revenue model aligns with privacy and the platform’s mission:

- Premium access to community analytics
- Contextual, non-invasive advertising based on content categories
- Institutional partnerships for depolarization and credibility research
- Optional creator tools for users who publish news content

This approach avoids exploiting personal data and maintains user trust.

Our app transforms news consumption into a collaborative, transparent, and community-driven process.

Through interactive features, offline-first architecture, caching strategies, and user-led credibility evaluation, the platform creates an environment where:

- Information is not ranked by opaque algorithms
- Credibility emerges from community contributions
- Users read critically and participate actively
- Insights reflect collective behavior rather than editorial bias
- Trust and transparency shape the entire experience

In essence: news comprehension powered by the community—not imposed by the system.



# 2. Micro-Optimizations - Sprint 4:

## Baseline Performance (Before Any Optimization)
Profiling Setup

Device: Medium Phone API 36 (Emulator)
Profiling Method: Find CPU Hotspots (Callstack Sample)
Test Scenario: Scroll down and up in NewsFeedScreen for approximately 19 seconds
Filter Applied: "newscard" to focus on our composable

Baseline Metrics:
Total CPU time (newscard filtered): 14.81 ms
Wall clock duration: 18.95 s
Active threads: 32
Main thread time: 9.26 ms


## Performance Points of Failure Identified

### 1.Image Loading Without Cache

Images downloaded from network on every scroll
No memory or disk cache policy
Blocking main thread waiting for network I/O
Excessive data consumption


### 2.Inefficient LazyColumn Item Recycling

No content type specification
Compose cannot efficiently recycle composables
Unnecessary recompositions during scroll
Excessive object creation

## Optimization 1: AsyncImage with Cache Policy
Problem Analysis
Performance Point of Failure: Repeated image loading from network during scroll operations.
Impact:

Main thread blocking while waiting for image downloads
Poor user experience with delayed image rendering
Excessive network data consumption
Wasted CPU cycles re-downloading same images

### Profiling BEFORE Optimization 1

Metrics:
CPU time (newscard): 14.81 ms
Duration: 18.95 s
Network I/O: High (images downloaded repeatedly)

<img width="969" height="502" alt="imagen" src="https://github.com/user-attachments/assets/4a4404a6-2844-4226-bcf4-e8ebeee14e1c" />
<img width="921" height="469" alt="imagen" src="https://github.com/user-attachments/assets/d68d3aab-c182-47f1-92a4-7ae64cde8acf" />
<img width="617" height="811" alt="imagen" src="https://github.com/user-attachments/assets/f12f306a-ece6-4869-aac6-079a24259a3d" />

### Code BEFORE:

<img width="642" height="609" alt="imagen" src="https://github.com/user-attachments/assets/82ac7161-ce41-4e8f-b6b1-ec5352a91fe3" />


### Code AFTER:

<img width="799" height="748" alt="imagen" src="https://github.com/user-attachments/assets/78105594-6788-4210-b2b5-0ca63e0f2738" />

### Important Imports:

<img width="568" height="94" alt="imagen" src="https://github.com/user-attachments/assets/fc295500-7b11-43f0-acc9-97fd597a6bb2" />

### Profiling AFTER Optimization 1

Metrics:
CPU time (newscard): 13.61 ms
Duration: 16.56 s
Network I/O: Reduced (images loaded from cache)

<img width="921" height="389" alt="imagen" src="https://github.com/user-attachments/assets/3791b198-cdbe-4d62-a614-63bb028906de" />
<img width="921" height="603" alt="imagen" src="https://github.com/user-attachments/assets/bdd2a775-5c59-4483-8b33-31e62a3ad53c" />
<img width="921" height="392" alt="imagen" src="https://github.com/user-attachments/assets/cfa6581e-448c-4453-863e-06d4abafa03d" />

After implementing micro-optimizations, CPU time decreased by 8.1% (14.81ms → 13.61ms) and overall duration improved by 12.6% (18.95s → 16.56s). Images now load from memory and disk cache instead of the network, delivering smoother scrolling with crossfade transitions. These changes align with Chapter 6 recommendations: leveraging caching to avoid missed opportunities, preventing main-thread blocking by eliminating network I/O during rendering, and reducing redundant downloads. The benefits include faster image loading, improved user experience through seamless scrolling, lower data consumption, and enhanced scalability for larger news feeds.

## Optimization 2: LazyColumn contentType Parameter

Problem Analysis:
Performance Point of Failure: LazyColumn without content type specification leads to inefficient composable recycling.

Impact:
Compose cannot optimize item reuse during scroll
More recompositions than necessary
Increased memory allocations
Degraded performance with long lists

## Profiling BEFORE Optimization 2 (After Optimization 1)

Metrics:
CPU time (newscard): 13.61 ms
Duration: 16.56 s
Recompositions: Not optimally recycled

## Implementation:
Strategy: Micro-optimization + Memory management (from course material Chapter 6)
Code BEFORE:

<img width="835" height="510" alt="imagen" src="https://github.com/user-attachments/assets/a8cacd15-100e-4322-82d9-75b1adfc31b8" />

Code AFTER:

<img width="792" height="609" alt="imagen" src="https://github.com/user-attachments/assets/91542481-9938-4508-8c7a-695c4a276ba1" />

### What Changed:

Added contentType = { "NewsCard" } parameter
Informs Compose that all items share the same layout structure
Enables more efficient composable recycling

### Profiling AFTER Optimization 2 (Both Optimizations Applied):

Metrics:
CPU time (newscard): 11.97 ms
Duration: 14.42 s
Recompositions: Optimized with better recycling

<img width="921" height="424" alt="imagen" src="https://github.com/user-attachments/assets/f66b5e6e-9802-4430-a624-cb7ece088877" />
<img width="921" height="423" alt="imagen" src="https://github.com/user-attachments/assets/ae7bcc2c-d953-43ab-8089-19a4521d5a4b" />

After further optimization, CPU time dropped by 12.0% (13.61ms → 11.97ms) and overall duration improved by 12.9% (16.56s → 14.42s). We enhanced composable reuse during scrolling and minimized unnecessary recompositions, following Chapter 6 guidelines: avoiding creation of redundant objects, using memory-friendly data structures, and optimizing list rendering with LazyColumn. These improvements deliver more efficient composable recycling, reduce memory allocations, improve scalability for large lists, and ensure smoother scrolling with fewer dropped frames.


# 3. Features Implementation:
Implemented Features Supporting the Value

The following app features reinforce our core value proposition:

- Notification Center: Keeps users engaged with updates on ratings, reactions, and discussions.
- Create News: Allows users to introduce their own articles, fostering diverse perspectives.
- Bookmarks and History: Help users track important content and revisit past reading.
- URL Sharing: Encourages collaborative knowledge exchange.
- Search Engine with Caching: Provides fast access to topics and offline usability.
- Night Mode: Improves comfort and long-term engagement.
- Persistent Session: Ensures seamless and continuous access to the platform.



### Kotlin:

Implemented by Jose Botello:

* Dark Mode: Now the user can go to the profile scrren, go to settings and select the darkmode.
* Categorization: The user can select the category of the news that wants to check.
* Searchbar: The user can write something on the searchbar. If it has matches with a news article, the article will show up. Otherwise will get a banner stating that there are no matches with the search.
* History: Now, on the profile screen, the user can check the history of the news that have read. Has a timestamp so the user can check when he read the new. Can delete the history if he wants to.
* Bookmarks: Now the user can save the news that likes the most! On the profile screen can check the news that have saved in the bookmarks. Can access back to them and delete his bookmarks too.
* Micro Optimization: Better optimization. Explained above
* BQ: #1 Can users make their experience more comfortable by customizing the app appearance?

Implemented by Samuel Ramírez:

* Fixed the register functionality: Before when a user registered, the application would not assign you a different user_id.
* Constraints in the comment section: Per new, a user can only make one comment.
* Post an Article: When the user is navigating through the news feed a floating button is presented. That button pops up a window for the user to post an article or news that the user has found online.
* BQ: #2 Can users contribute content to the community by submitting news or web content found online?

Implemented by Milton Mesa:
* URL/QR sharing feature: an user can click on a "share" button that redirects to a view of a QR code of the news item's URL. This feature involves caching strategy for storing the QR locally and retrieving it when the connection is lost.
* Session Persistence: if the user is logged in successfully and then closes the app, the session is restored when he opens it again, unless he explicitly chooses to log out. This feature implements local storage via shared preferences to store the credentials of the user and log in automatically.
* BQ: #3 Can the content shown on the home page be personalized for the user? 

# 4. Views implementation:
Several views were implemented on this sprint, namely:
* Create a new post view:
<img width="369" height="825" alt="image" src="https://github.com/user-attachments/assets/94739323-9504-40d4-9468-80150c3a2e37" />

* Bookmarks:
<img width="364" height="798" alt="image" src="https://github.com/user-attachments/assets/72cbddd3-3161-4143-ac3d-6c7419d91288" />

* History: 
<img width="375" height="823" alt="image" src="https://github.com/user-attachments/assets/b2cfe2af-126a-4c6b-8f72-2b8135059c78" />

* User settings:
<img width="404" height="816" alt="image" src="https://github.com/user-attachments/assets/3ebda722-46cc-430a-8187-f28937dcebdc" />

* Share QR/URL:
<img width="370" height="824" alt="image" src="https://github.com/user-attachments/assets/ed77f086-f496-47d1-9ada-52830e57f58c" />


# 5. Business Questions:

- H.1 BQ1: Can users make their experience more comfortable by customizing the app appearance?
(Metric: % users with dark_mode enabled)

- H.2 BQ2: Can users contribute content to the community by submitting news or web content found online?
 (Metric: number of news_items created by users per week)

- H.3 BQ3: Can the content shown on the home page be personalized for the user? 
(Metric: share of home impressions coming from users' favorite categories)

- H.4 BQ4: Are users aware of the actions they performed to evaluate their behavior in the app? 
(Metric: events per user — ratings, comments, reads)

- H.5 BQ5: Which source/platform (e.g., X, Instagram, Facebook) or newspaper do users feel least satisfied with, by category? 
(Metric: avg rating per source_domain + category)




## Ethics Video:
[Ethics Video](https://youtu.be/Dy7PTdgmR0k)