# Sprint 4 – Features, Business Questions and Technical Strategies

## Value proposition of the app

Our app is a university-focused marketplace that connects students, campus businesses and couriers in a single mobile platform. The value proposition is built around the features we actually implemented in this project, the business questions we are able to answer, the proposed revenue model, and the data we collect.

### Core value for students

For students, the app reduces friction in three key moments: discovering, evaluating and buying.

Implemented features that support this:

- **Explore Buyer (Kotlin)**  
  - Students can browse businesses by category, use search and (through navigation) reach the map view.
  - They can discover new sellers and services quickly instead of relying on scattered WhatsApp groups or Instagram stories.

- **Business Detail (Flutter)**  
  - Rich profile for each business: description, category, rating, and a curated set of top products.
  - Students see, at a glance, what a seller offers and how others rate it.

- **Product Detail (Flutter & Kotlin)**  
  - Detailed view of each product: price, description, image and rating.
  - Integration with ratings/reviews so students can evaluate sellers and couriers before ordering.

- **Cart (Kotlin)**  
  - Students can add products to a cart and complete purchases, especially aligned with their schedule (e.g., between classes).

This combination makes it faster and safer for students to decide **where to buy** and **who to trust**, inside the university environment.

### Core value for businesses and couriers

For campus businesses and couriers, the app provides structured visibility and concrete signals of trust and demand.

Implemented features that support this:

- **Ratings and reviews (via Product Detail, both platforms)**  
  - Sellers and couriers can build a reputation based on actual interactions.  
  - The platform can highlight reliable partners (higher ratings, more reviews).

- **Map usage and search flows (via Explore Buyer + Map view)**  
  - Businesses can be discovered by proximity and through relevant search queries.  
  - Map and search events show how students are finding them.

- **Cart and purchases during class changes**  
  - Cart and checkout events reveal peak purchase times, especially around class-change windows.
  - Businesses can adapt production, staffing and promotions to those time slots.

This transforms the app into an acquisition and analytics channel for campus businesses, instead of just a “catalog”.

### Business questions and evidence for decision-making

The value proposition is tied directly to the business questions we can answer with our instrumentation:

- **Ratings and trust (Type 3 question)**  
  *“How frequently do students use the ratings and reviews feature, and what does this reveal about trust in the platform?”*  
  - Supported by Product Detail on both Flutter and Kotlin.  
  - Allows us to see whether rating is actually used, which sellers are trusted, and whether new users adopt the feature.

- **Map usage**  
  *“How intensively do students use the map view to discover businesses and couriers?”*  
  - Supported by the map view and navigation from Explore Buyer.  
  - Shows if location-based discovery is relevant and justifies maintaining/improving the map UX.

- **Search → visit conversion**  
  *“After using the search feature, how many users decide to visit a business or product detail?”*  
  - Supported by search events in Explore Buyer and tagged openings of Business Detail / Product Detail.  
  - Indicates whether search results are relevant or if we must improve ranking or filters.

- **Purchases during class-change windows**  
  *“How many purchases occur during class-change time windows?”*  
  - Supported by Cart events and checkout timestamps.  
  - Aligns the app with the real daily rhythm of the campus and allows time-based promotions.

- **Accounts created per day / daily logins**  
  *“How many new accounts are created per day?”*  
  *“How many logins occur per day?”*  
  - Supported by sign-up/sign-in flows (Flutter & Kotlin) and the backend auth service.  
  - These metrics measure adoption and retention, which are essential for any monetization strategy.

Because these BQs are directly connected to implemented features, the data is not abstract; each metric corresponds to actual interactions inside the app.

### Proposed revenue model and use of collected data

Our revenue model is designed to use the data we collect without degrading the user experience:

1. **Transaction-based commissions**  
   - A small commission on each order placed through the Cart.  
   - Class-change time analytics can support dynamic promotions (e.g., “happy blocks” between classes).

2. **Promoted visibility for businesses**  
   - Paid “featured” slots in:
     - Explore Buyer lists,
     - Map view (highlighted pins),
     - Search results.  
   - We can price or prioritize promotions based on measured demand (map usage, search conversion, popular time windows).

3. **Analytics subscription for businesses and couriers**  
   - Sellers can access dashboards with:
     - Ratings and trust indicators over time.
     - Map discovery vs. search discovery.
     - Purchase peaks during class changes.
     - New user growth and active user patterns.  
   - This aligns directly with our BQs and the events we already collect.

In summary, the app’s value proposition combines:
- A **better buying experience** for students (fast discovery, trust through ratings).  
- **Real, actionable analytics** for campus sellers and couriers.  
- A **sustainable revenue model** built on top of actual behavior data (BQs), not on intrusive ads.

---

## Micro-optimization strategies

This section explains the micro-optimizations applied in the app, following the required cycle:

1. **Profile before changes**  
2. **Implement optimizations**  
3. **Profile again and justify the impact**

We consider both platforms:
- **Kotlin (Android)** using Android Studio Profiler (CPU, Memory, Network).
- **Flutter** using Flutter DevTools (Performance, Memory, Network).

### Profiling setup before optimization

Before implementing any micro-optimization, we defined concrete scenarios and measured them:

- **Scenario A – Explore Buyer (Kotlin)**  
  - Open the Explore Buyer screen from a cold start.  
  - Apply a category filter and perform a search.  
  - Scroll through the list and open several Product Detail screens.

- **Scenario B – Business Detail + Product Detail (Flutter)**  
  - Open Business Detail from a list or map.  
  - Open multiple Product Detail screens.  
  - Interact with ratings (view and potentially submit).

- **Scenario C – Auth + prefetch (both platforms)**  
  - Sign up or sign in.  
  - Immediately navigate to Explore Buyer or Business Detail.  

- **Scenario D – Cart (Kotlin)**  
  - Add products to the cart from Product Detail.  
  - Open the Cart, update quantities and (if implemented) perform checkout.

From the profiling tools we observed, before optimizations:

- Repeated network calls for the same business/product when navigating back and forth.
- Spikes in CPU and memory when loading image-heavy lists (Explore Buyer, Product Detail).
- Noticeable delays in showing content after login.
- UI jank (dropped frames) during scroll when data and images were both loaded on the main thread.

These observations guided the micro-optimizations described below.

### Optimization 1 – Asynchronous prefetch on authentication

**Goal:** Reduce perceived latency right after login/sign-up by pre-loading useful content in the background.

**Design and implementation:**

- **Trigger:**  
  When the user taps **“Sign in”** or **“Create account”**, we start a background prefetch task.

- **Data fetched:**
  - Top products from a subset of businesses (e.g., most popular or nearby).
  - Any summary data needed for the first screens after login (Explore Buyer / Business Detail).

- **Flutter side:**
  - Uses `async/await` / Futures to:
    - Kick off prefetch in the background.
    - Avoid blocking the authentication UI.
  - Results are stored in local storage so Product Detail and Business Detail can reuse them.

- **Kotlin side:**
  - Uses `viewModelScope.launch(Dispatchers.IO)` to:
    - Fetch the same top products.
    - Store them in Room and in-memory caches before the user reaches Explore Buyer.

**Profiling impact (qualitative):**

- The first load of Explore Buyer and Business Detail after login shows data faster because:
  - A significant part of the data is already in memory or local storage.
- CPU and network usage are shifted earlier (during the auth flow), avoiding sharp spikes when the user interacts with the main screens.
- The main thread stays more responsive during the first navigation after login.

### Optimization 2 – Local storage as primary read path (offline-first behavior)

**Goal:** Avoid blocking the UI on network calls and improve cold-start performance by reading from local storage first.

**Design and implementation:**

- **Kotlin (Explore Buyer, Product Detail, Cart):**
  - Uses Room as a persistent cache for:
    - Businesses and their top products.
    - Recently viewed products.
    - Cart contents.
  - Read flow:
    1. On opening a screen, the ViewModel first reads from Room (fast local I/O).
    2. Immediately updates the UI with cached data.
    3. In parallel, launches a coroutine on `Dispatchers.IO` to:
       - Fetch fresh data from the backend.
       - Update Room and in-memory caches.
       - Push an updated state to the UI when ready.

- **Flutter (Business Detail, Product Detail):**
  - Uses a local storage mechanism to:
    - Store prefetched products and the last viewed items.
  - Read flow:
    1. Try to load from local storage.
    2. If available, render immediately.
    3. Asynchronously fetch fresh data and update the local store and UI.

**Profiling impact (qualitative):**

- Time to first meaningful content on Explore Buyer and Product Detail decreases, because rendering does not wait for network.
- Fewer network calls in scenarios such as rapid re-opening of a business or product.
- The app continues to behave acceptably when network latency is high or temporarily unavailable.

### 3.4 Optimization 3 – Multi-layer caching for data and images

**Goal:** Reduce repeated network usage and avoid re-computing or re-fetching the same data.

**Data caching:**

- **In-memory caches (Kotlin and Flutter):**
  - ViewModels hold in-memory maps/lists keyed by IDs for:
    - Businesses.
    - Products.
  - When a Product Detail or Business Detail is requested:
    - The ViewModel first checks the in-memory cache.
    - Only if data is missing or stale does it hit Room or the backend.
  - LRU-like policies are used to limit memory usage.

- **Persistent cache (Room / local storage):**
  - Acts as a second level when in-memory data is evicted or not yet loaded.
  - Keeps frequently used entities available across sessions.

**Image caching:**

- **Kotlin:**
  - Uses Coil with:
    - Memory cache for fast re-display when scrolling.
    - Disk cache to avoid re-downloading images.
- **Flutter:**
  - Uses Flutter’s image cache or a dedicated package (e.g., `cached_network_image`) to:
    - Cache images for Business Detail, Product Detail and Explore Buyer.
    - Reduce bandwidth and speed up image loading.

**Profiling impact (qualitative):**

- Network profiler shows fewer requests for the same resources when scrolling or revisiting details.
- Memory profiler shows more stable memory usage with fewer large allocations and less frequent garbage collection.
- Scroll and navigation are smoother because images appear instantly from cache instead of waiting for downloads.

### 3.5 Optimization 4 – Concurrency tuning and elimination of redundant work

**Goal:** Use concurrency in a structured way to avoid duplicated work and keep the UI thread free.

**Kotlin (coroutines):**

- All network and database operations run on `Dispatchers.IO` inside `viewModelScope`.
- We avoid launching new fetch jobs if:
  - A previous job for the same resource is still running.
  - The data is already up to date (checked via last-updated timestamps).
- Search in Explore Buyer can be debounced so that:
  - Quick typing does not trigger a separate network request for every character.

**Flutter (async/await):**

- Business Detail and Product Detail use asynchronous calls so:
  - Multiple independent requests (e.g., product info + rating) can run in parallel.
  - The main UI thread remains responsive while data is being loaded.

**Profiling impact (qualitative):**

- CPU profiler shows fewer overlapping network calls and less duplicated work.
- The main thread has fewer long tasks, reducing frame drops in heavy screens (lists, map, product detail).

### 3.6 Summary of profiling before vs. after

Across the defined scenarios (Explore Buyer, Business Detail, Product Detail, Auth + prefetch, Cart), the before/after profiling shows:

- **Lower perceived latency:**
  - Key screens now show cached data first and then refresh, instead of starting empty and waiting for the network.
- **Reduced network usage:**
  - Thanks to data and image caching, repeated navigation does not trigger repeated downloads.
- **Smoother UI:**
  - Moving work to background threads (coroutines/Futures) and reusing cached images reduces dropped frames during scroll.
- **Better resilience to connectivity issues:**
  - Users can still see businesses, products and cart contents when the network is slow or temporarily unavailable.

Screenshots and detailed metrics from Android Studio Profiler and Flutter DevTools (CPU, Memory, Network) are included in the Wiki as evidence of these improvements.


## 1. Features by sprint and platform

### 1.1 Overview by view and platform

- **Flutter views (Sprint 4):**
  - `Business Detail` (new implementation in Sprint 4)
  - `Product Detail` (new implementation in Sprint 4, required for BQ about product rating)

- **Kotlin views (Sprint 4):**
  - `Explore Buyer` (new implementation in Sprint 4, enhanced from previous Home)
  - `Cart` (new implementation in Sprint 4)
  - `Product Detail` (new implementation in Sprint 4, aligned with Flutter’s feature)

> Note: Sprints 2 and 3 already provided the core entities (businesses, products, categories, ratings), basic Home/Explore screens, and the initial definition of BQs. Sprint 4 focuses on cross-platform feature completeness and micro-optimizations (concurrency, connectivity, local storage, caching).


### 1.2 Features per sprint

#### [Sprint 2] – Core marketplace foundation (already implemented)

- User authentication (sign up / sign in) via backend.
- Basic buyer Home screen:
  - List of businesses with name, category and image.
- Basic business and product data model:
  - Retrieval of businesses and products from the backend service.
- Simple navigation:
  - Navigation from Home → Business (basic) detail.

#### [Sprint 3] – User experience and analytics (already implemented)

- Category exploration:
  - Category filters for buyers (food, stationery, tutoring, accessories, etc.).
- Popularity and rating:
  - Business rating and popularity metrics (visits, average rating).
- Definition of key BQs:
  - Categories most visited.
  - Most popular businesses.
- Basic instrumentation for analytics:
  - Event tracking when opening a business, selecting a category, and viewing products.

#### [Sprint 4] – Cross-platform detail views and micro-optimized flows (this sprint)

##### Flutter – Business Detail

- **Feature description**
  - Detailed view for a selected business, including:
    - Business name, category, description and rating.
    - List of top products (e.g., best sellers or recommended products).
  - Integration with authentication flow:
    - When the user taps “Sign in” or “Create account”, the app triggers a background prefetch task.

- **Strategies implemented (2–3 per feature)**
  - **Concurrency:**
    - On “Sign in / Create account”, a background asynchronous task (separate thread/Future) prefetches:
      - Top products from selected businesses.
    - Prefetch runs in parallel with the authentication UI, avoiding blocking the main thread.
  - **Connectivity:**
    - Online-first: when network is available, Business Detail fetches fresh data from the backend.
    - Offline-aware: if the network is unavailable, Business Detail falls back to locally stored data (prefetched products).
  - **Local storage:**
    - Prefetched top products are stored in local storage (e.g., a local database or key-value store) so that:
      - Products can be loaded even when the device temporarily loses connectivity.
      - Business Detail can show a “cached” product list on subsequent visits.
  - **Caching:**
    - Product and business images are cached using Flutter’s image cache (or a dedicated image caching package).
    - Once loaded, images are reused from memory/disk cache, reducing data usage and improving scroll performance.

---

##### Flutter – Product Detail

- **Feature description**
  - Detailed view for a single product, including:
    - Product name, description, price, image.
    - Product rating and, optionally, number of reviews.
  - This view is necessary to fully support the **Sprint 3 BQ on product ratings**.

- **Strategies implemented**
  - **Concurrency:**
    - Asynchronous loading of product information when entering the Product Detail view.
    - Any additional calls (e.g., loading ratings or similar products) are performed in parallel in the background.
  - **Connectivity:**
    - Online-first retrieval of latest product data and rating from the backend.
    - If the device is offline, the view shows the last cached version of the product data (if available).
  - **Local storage:**
    - Recently viewed products are stored locally so that:
      - The user can re-open Product Detail without a full network request.
      - Product Detail can be displayed when the network is temporarily unavailable.
  - **Caching:**
    - Product images are cached to minimize repeated downloads.
    - Cached images are reused across both Business Detail and Product Detail views.

---

##### Kotlin – Explore Buyer

- **Feature description**
  - Enhanced Explore/Home view dedicated to buyers, including:
    - Business list with category filters.
    - Optional ranking or highlighting of top businesses.
    - Integration with prefetching to improve initial load.

- **Strategies implemented**
  - **Concurrency (Kotlin coroutines):**
    - `viewModelScope` is used to launch background coroutines on `Dispatchers.IO` to:
      - Fetch businesses and their top products from the backend.
      - Update local storage and in-memory caches without blocking the UI.
  - **Connectivity:**
    - Online-first: Explore Buyer fetches fresh data from the backend when available.
    - Offline-aware: if the network is unavailable, the screen loads businesses and products from local storage (Room) and memory cache.
  - **Local storage (Room):**
    - Explore Buyer uses Room entities (e.g., cached businesses and top products) via DAOs.
    - On app start, Explore Buyer:
      - First loads data from Room to render the UI quickly.
      - Then refreshes data from the backend and updates Room + caches.
  - **Caching (in-memory + image caching):**
    - Business and product data are cached in memory so that repeated visits to Explore Buyer do not trigger redundant network calls.
    - Images are loaded via an image loading library (e.g., Coil) with memory and disk caching enabled.

---

##### Kotlin – Cart

- **Feature description**
  - Cart view for buyers, allowing:
    - Adding products to the cart.
    - Viewing current cart contents.
    - (If implemented) Updating quantities or removing items.

- **Strategies implemented**
  - **Caching (core strategy for this feature):**
    - Cart contents are stored and cached locally so the state persists across:
      - App restarts.
      - Temporary network issues.
    - The cart is usually managed through:
      - An in-memory structure in the ViewModel for instant updates.
      - A local persistence (e.g., Room or SharedPreferences/DataStore) to keep cart state.
  - **Local storage:**
    - The cart uses local storage to ensure that items are not lost if:
      - The app is closed.
      - The device goes offline.
  - **Concurrency (if applicable):**
    - Any price updates, synchronization with backend, or coupon validation are done in coroutines on `Dispatchers.IO`, keeping the UI responsive.

---

##### Kotlin – Product Detail

- **Feature description**
  - Detailed product view on the native Kotlin app side (mirroring the Flutter implementation), including:
    - Name, description, price, product image.
    - Product rating and number of reviews.
  - Aligns with the Sprint 3 BQ about product ratings and ensures both platforms share a similar feature set.

- **Strategies implemented**
  - **Concurrency (coroutines):**
    - Product details, ratings and related data are fetched asynchronously from `viewModelScope`.
    - Background coroutines handle network and database calls.
  - **Connectivity:**
    - Online-first: always attempts to fetch the latest product info and rating from the backend.
    - Offline-aware: product information is loaded from local storage when the network is not available.
  - **Local storage (Room / local DB):**
    - Recently viewed products are stored locally to support offline access and faster re-open of the Product Detail screen.
  - **Caching:**
    - Product images are cached via Coil (memory + disk).
    - Any product metadata kept in memory cache can be reused when navigating back and forth between Explore and Product Detail.

---

## 2. Business Questions (BQs)

### Sprint 4 BQs (enabled/completed with new features)


- **BQ-S4-1 (Type 3 – ratings & trust):**  
  How frequently do students use the ratings and reviews feature to evaluate sellers or couriers, and what do usage patterns reveal about trust in the platform?

  - Supported by:
    - **Product Detail (Flutter):** users viewing and submitting ratings/reviews for products and associated sellers/couriers.
    - **Product Detail (Kotlin):** same events on the native Android client.
    - **Explore Buyer (Kotlin):** filtering/sorting by rating or entering from high-rated items.
    - **Backend analytics:** aggregation of rating/review events per seller/courier and per product.

---

- **BQ-S4-2:**  
  How intensively do students use the map view to discover businesses and couriers?

  - Supported by:
    - **Map view / Business map screen (Kotlin):** open/close events of the map, pan/zoom interactions, marker taps.
    - **Explore Buyer (Kotlin):** navigation entry points that lead into the map (e.g., “View on map” buttons).
    - **Backend analytics:** counters of map sessions, marker selections and map-based navigation flows.

---

- **BQ-S4-3:**  
  After using the search feature, how many users actually decide to visit a business or product (i.e., conversion from search to detail view)?

  - Supported by:
    - **Explore Buyer (Kotlin):**
      - Search queries triggered by the user.
      - Clicks on search results.
    - **Business Detail (Flutter/Kotlin):** openings that are tagged as coming from a search result.
    - **Product Detail (Flutter/Kotlin):** openings that are tagged as coming from a search result.
    - **Backend analytics:** funnel metrics from “search started” → “result clicked” → “detail viewed”.

---

- **BQ-S4-4:**  
  How many purchases occur during class-change time windows (e.g., between scheduled class blocks)?

  - Supported by:
    - **Cart (Kotlin):** checkouts / “place order” actions with timestamps.
    - **Product Detail (Flutter/Kotlin):** “add to cart” events used to approximate demand around class-change periods.
    - **Backend order records:** final purchase timestamps grouped by time ranges (e.g., 9:50–10:10, 10:50–11:10, etc.).

---

- **BQ-S4-5:**  
  How many new accounts are created per day?

  - Supported by:
    - **Sign-up flow (Flutter/Kotlin):** account creation events with creation timestamp.
    - **Backend auth service:** daily aggregation of new user records.

---

- **BQ-S4-6:**  
  How many logins occur per day?

  - Supported by:
    - **Sign-in flow (Flutter/Kotlin):** successful login events with timestamp.
    - **Backend auth service:** daily aggregation of login events per user and per device.
---

## 3. Connectivity strategy

The app uses an **online-first with offline support** strategy, implemented consistently across Flutter and Kotlin:

- **Online-first:**
  - Whenever there is connectivity, data is fetched from the backend:
    - Businesses, products, ratings, and popular/top product lists.
- **Offline support:**
  - If connectivity is lost:
    - Explore Buyer (Kotlin) loads businesses and products from Room.
    - Business Detail and Product Detail (Flutter and Kotlin) load prefetched products from local storage.
    - The Cart (Kotlin) works entirely with local data and does not depend on an active connection to show the cart state.
- **Consistency:**
  - Both platforms follow the same principles so that the user experience is consistent regardless of the client technology.

---

## 4. Local storage strategy

Local storage is used to improve performance and provide continuity when the device is offline.

- **Kotlin (Android):**
  - Uses a local database (Room) to:
    - Store businesses and their top products.
    - Store recently viewed products.
    - Optionally store cart items.
- **Flutter:**
  - Uses a local storage mechanism (e.g., local DB or key-value store) to:
    - Cache prefetched top products when the user signs in or creates an account.
    - Store recently viewed products for Product Detail.
- **Cart persistence (Kotlin):**
  - Maintains cart contents locally so the user does not lose their cart:
    - Across app restarts.
    - In offline scenarios.

---

## 5. Multi-threading (concurrency) strategy

The app relies on **structured concurrency** to keep the UI responsive:

- **Flutter:**
  - Asynchronous Futures / async–await for:
    - Prefetch of top products when the user taps “Sign in” or “Create account”.
    - Loading of business and product details without blocking the UI thread.
- **Kotlin (Android):**
  - **Kotlin Coroutines** with `viewModelScope`:
    - Network and database operations run on `Dispatchers.IO`.
    - UI updates are posted back to the main thread.
    - When the ViewModel is cleared, coroutines are cancelled automatically.
- **Usage in features:**
  - Business Detail (Flutter): background prefetch while authentication flow is shown.
  - Product Detail (Flutter/Kotlin): loading details and ratings asynchronously.
  - Explore Buyer (Kotlin): simultaneous load of businesses, categories and top products.
  - Cart (Kotlin): background synchronization or price refresh (if implemented).

---

## 6. Caching strategy

Caching is applied at multiple layers to reduce latency, network usage and memory pressure:

- **In-memory data cache:**
  - Kotlin:
    - In-memory caches for businesses and products in the ViewModels.
    - Reused when revisiting Explore Buyer or Product Detail, avoiding redundant network calls.
  - Flutter:
    - In-memory representation of business and product data, especially for prefetched top products.

- **Local persistent cache:**
  - Kotlin:
    - Room acts as a persistent cache for:
      - Businesses and their top products.
      - Recently viewed products.
      - Cart contents.
  - Flutter:
    - Local storage of prefetched products so Business Detail and Product Detail can work offline or with faster loading.

- **Image caching:**
  - Kotlin:
    - Coil is used for image loading with:
      - Memory cache for fast re-display during scrolling.
      - Disk cache to avoid re-downloading the same images.
  - Flutter:
    - Uses Flutter’s image cache or a caching package (e.g., `cached_network_image`) to:
      - Cache business and product images.
      - Reduce network usage and improve perceived performance.

- **Cache usage per feature:**
  - Business Detail (Flutter):
    - Caches images and prefetched product lists.
  - Explore Buyer (Kotlin):
    - Caches business lists and images for fast re-rendering.
  - Product Detail (Flutter & Kotlin):
    - Caches product information and images.
  - Cart (Kotlin):
    - Caches cart state persistently so items are preserved.

Ethics video: 
https://youtu.be/tO3oVC-vyUY