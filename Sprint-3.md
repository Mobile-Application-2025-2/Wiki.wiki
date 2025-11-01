# 1. Sprint Summary
# 2. Delivered Functionalities
# 3. Business Question (BQ)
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
