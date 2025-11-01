# 1. Sprint Summary

During this sprint, we finalized all functionalities initially developed in Sprint 2 and incorporated improvements based on the Viva Voce feedback.

## Completed functionalities from Sprint 2
- **User authentication and registration:** Full integration with Supabase Auth, including email verification and session persistence.
- **Student verification:** Refactored Student Code module using the MVVM architecture, ensuring validation through camera capture and text input.
- **Explore view:** Allows users to browse businesses and products filtered by category, price, or popularity.
- **Shopping cart:** Supports adding, editing, and removing products, now extended with offline-first capability (Outbox pattern).
- **Favorites system:** Users can mark and unmark products as favorites, with automatic synchronization once connectivity is restored.
- **User profile:** Displays basic user information, editable from local storage for instant feedback.
- **Business analytics integration:** Initial dashboard endpoints connected to the database to collect metrics for the defined Business Questions (BQs).

## Improvements based on Viva Voce feedback
1. **UI consistency:** Unified color palette, typography, and component spacing across screens to meet Material Design guidelines.
2. **Navigation flow:** Fixed route transitions between Login → Student Code → Home screens to ensure smoother UX.
3. **Data validation:** Added client-side validation for user inputs (email, student code, product forms).
4. **State management:** Refactored several modules to fully follow the MVVM pattern, separating logic (ViewModel) from UI (View).
5. **Error handling:** Introduced snackbar alerts and try/catch wrappers in API calls to manage network and validation errors.
6. **Performance:** Reduced initial loading time by caching assets and using lazy-loading for images.

## New additions for Sprint 3
- **Offline-first support (Eventual Connectivity):** Added Outbox pattern for Cart and Favorites.
- **Caching and Local Storage:** Integrated Hive for persistent data and cache-then-network strategy for product listings.
- **Threading optimization:** Introduced concurrency with `compute()` and background synchronization to prevent UI blocking.

These updates ensure the app is stable, scalable, and aligned with the sprint’s technical goals before adding advanced features like caching and concurrency.

# 2. Eventual Connectivity Strategy

## A) Catalog/Home read flow with cache-then-network
**Views:** home_buyer, home_page_buyer

**Behavior**
- When the user opens the home screen, the repository instantly serves cached businesses and products so that the UI renders without waiting for the network.
- If the device is online and the cache Time-To-Live (TTL) has expired (for example, 15 minutes) or the user performs a pull-to-refresh action, the repository fetches updated data from the API and replaces the cache. The list refreshes seamlessly without blocking the interface.

**Why this choice**
- It provides immediate feedback and usability even when the network is slow or absent.
- It improves perceived performance with minimal architectural complexity.
- It focuses on read-heavy views where users spend most of their time.

**Design**
- Repository pattern using local storage (Hive) for cached data.
- Cached entities: list of businesses and products required by the home views.
- TTL controls data freshness; manual pull-to-refresh always forces an update.

**Edge cases**
- When the cache is empty and there is no connectivity, the app displays an empty state with an “Offline” banner and a retry option once the connection is restored.

---

## B) Login with offline session resume
**View:** login

**Behavior**
- If a valid session token exists locally, the user can enter a read-only home mode backed by cached data even while offline.
- If there is no valid session, the login screen shows a clear “No connection” banner, and the sign-in button remains disabled until connectivity returns.

**Why this choice**
- Avoids unnecessary lock-outs for returning users during connectivity issues.
- Maintains security by preventing new logins without server verification.
- Simple to implement using the session data already persisted from previous logins.

**Design**
- Session manager reads a locally stored token and its expiration time.
- Conditional navigation:  
  - **Valid session + offline:** route to cached home.  
  - **No session or expired token:** stay on login with offline notice.  
- Network-required actions in offline mode remain disabled.

**Edge cases**
- If the stored token has expired while offline, the app stays on the login screen, showing a disabled submit button and the offline message.

---

## Architecture components (shared by A and B)
- **Local store (Hive/SQLite):**  
  - `products_cache`, `business_cache`, `session_local`
- **ConnectivityService:** emits online/offline status as a reactive stream.
- **Repository layer:** manages cache TTL and API access, serving cached data first and refreshing when online.
- **UI elements:** offline banner, pull-to-refresh, and empty-state placeholders for cold-start offline mode.


# 3. Business Question (BQ)

| # | Question | SE4MA Type | Assigned to |
|:--:|:--|:--:|:--|
| 1 | How many new accounts are created each day? | 4 – Data-driven benefits | Daniel Ortiz |
| 2 | What are the most searched categories within the app? | 3 – Feature analysis | María Paula |
| 3 | Which “favor” services (e.g., bringing snacks, making lines, picking up items) are most requested, and which are rarely used? | 4 – Data-driven benefits | Daniel Ortiz |
| 4 | What are the most popular businesses among users? | 2 – User experience improvement | Daniel Fuentes |
| 5 | What are the most popular products within each business? | 2 – User experience improvement | César |
| 6 | How many purchases are completed using the shopping cart? | 4 – Data-driven benefits | Julián Rolón |
| 7 | At what time of day are most purchases made within the app? | 4 – Data-driven benefits | Javier |
| 8 | How many days typically pass since a user’s last order, and what patterns help determine the optimal timing for personalized reminders? | 2 – User experience improvement | Javier |
| 9 | Which payment methods (e.g., bank transfer, Nequi, university card) are least used, and what insights does this provide about which options to prioritize or phase out? | 3 – Feature analysis | Julián Rolón |
| 10 | How long have users been at the university, and in which semester are they currently enrolled? | 4 – Data-driven benefits | Daniel Fuentes |
| 11 | How many people decide to visit a business after searching for it in the app? | 4 – Data-driven benefits | María Paula |
| 12 | How frequently do users use the map feature within the app? | 3 – Feature analysis | César |


# 4. Eventual Connectivity Strategy

We apply lightweight concurrency techniques to the existing app screens (`home_buyer`, `home_page_buyer`, `login`) to improve responsiveness and reduce blocking operations. These strategies are simple to implement and maintain while being fully compatible with the current repository and caching design.  

## A) Background parsing and ranking with `compute()` (Isolates)
**Views:** home_buyer, home_page_buyer

**Goal**  
Keep the UI responsive when handling large product or business lists by moving JSON decoding, mapping, and sorting to a background isolate.

**Design**
- The main isolate fetches cached or remote data.
- A helper function runs inside `compute()` to parse and sort the data in a background isolate.
- The UI displays a loading skeleton while parsing occurs, then renders the processed list once completed.

**Implementation Example**

```dart
final raw = await dataSource.getProductsRaw();

// Offload heavy processing
final uiModels = await compute(_parseAndSortProducts, raw);

state = state.copyWith(products: uiModels);

List<ProductUI> _parseAndSortProducts(String rawJson) {
  final list = (jsonDecode(rawJson) as List).cast<Map<String, dynamic>>();
  final models = list.map(Product.fromJson).toList();
  models.sort((a, b) => b.popularity.compareTo(a.popularity));
  return models.map(ProductUI.fromDomain).toList();
}
````

**Why this works**

* Prevents UI freezing during JSON parsing and sorting.
* Uses Flutter’s built-in `compute()` API—simple and efficient for the current data scale.
* Requires minimal changes to the existing home screen ViewModel.

**User Experience**

* Home screens render cached data immediately.
* While background parsing runs, a skeleton loader provides visual feedback.
* Once completed, the processed list replaces the placeholder seamlessly.

---

## B) Parallel data fetching with `Future.wait`

**Views:** home_buyer, home_page_buyer

**Goal**
Load multiple independent datasets (businesses, products, categories) concurrently instead of sequentially, reducing total wait time on the home screens.

**Design**

* Launch multiple asynchronous repository calls in parallel.
* Await all results together using `Future.wait`.
* Combine and process the results once all futures complete.

**Implementation Example**

```dart
final results = await Future.wait([
  repository.getBusinessesRaw(),
  repository.getProductsRaw(),
  repository.getCategoriesRaw(),
]);

final businesses = await compute(_parseBusinesses, results[0]);
final products = await compute(_parseAndSortProducts, results[1]);
final categories = parseCategories(results[2]);

emit(HomeState(
  businesses: businesses,
  products: products,
  categories: categories,
));
```

**Why this works**

* Executes multiple network or cache reads concurrently, reducing load time.
* Complements background processing with `compute()` for better responsiveness.
* Integrates cleanly into the existing architecture without modifying the UI layer.

**User Experience**

* The home screen loads faster and remains smooth while multiple operations run in parallel.
* Pull-to-refresh can reuse the same logic to reload data efficiently.



# 5. Local Storage Strategy
# 6. Multi-Threading / Concurrency Strategy
# 7. Caching Strategy
Primary strategy: Cache-then-Network Repository pattern

What we cache:
- Product listings, categories, and analytics responses (e.g., top visited products).
- Each cache entry includes a timestamp (TTL = 15 minutes).

Implementation:
- A ProductRepository first serves data from local Hive cache, then (if online) fetches updated data from the Supabase API and replaces the cached version.
- The UI (Explore and Home screens) always renders immediately from cached data for fast startup.
- cached_network_image handles image caching automatically at the OS level.

Cache invalidation policy:
- If cache age > 15 minutes or user triggers pull-to-refresh, repository refreshes data from the network.
- Old entries are overwritten atomically to prevent stale reads.

Why this works well:
This approach minimizes redundant network calls, accelerates app loading times, and ensures users can still explore products offline. It complements the local storage and eventual connectivity mechanisms by providing a quick-access layer for read operations.

# 8. Repository and Workflow
# 9. Delivery and Real Device Testing
# 10. Viva Voce Checklist
