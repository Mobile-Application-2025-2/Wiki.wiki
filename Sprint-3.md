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


# 2. Delivered Functionalities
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
Primary strategy: Offline-first Cart and Favorites (Outbox pattern + Cache-then-Network)

What it covers:
1. Adding or removing items from the shopping cart while offline.
2. Marking or unmarking products as favorites while offline.
3. Viewing cached product lists even when the connection is unstable.

Architecture:
- Local storage: Hive database stores pending operations (outbox table) and cached data (products, favorites, cart).
- Outbox pattern: each local mutation (add/remove favorite or cart item) generates an operation record with an operation ID, type (CART/FAV), method (POST/DELETE), payload, and retries counter.
- SyncService: listens for network state changes through ConnectivityService. When online, it dequeues pending operations and synchronizes them with the backend (Supabase).
- Conflict resolution: idempotent operations (unique opId) + last-write-wins policy to maintain consistency.

UI behavior:
- When offline, users can continue interacting with their cart or favorites.
- The app displays a banner: “You are offline — actions will sync later.”
- Once the connection is restored, a toast “Changes synced successfully” appears and the pending queue clears.

Why this works well:
It ensures a consistent experience in unstable university Wi-Fi environments. The user interface stays responsive, and data eventually converges with the backend once connectivity is restored.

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
