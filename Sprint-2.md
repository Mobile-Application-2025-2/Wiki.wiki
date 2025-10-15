# View mockups

**Used typography:** Poppins

**link:** https://www.figma.com/design/AZzrLdHA3PEpS3E5KLpjNF/unimarket-mockups?node-id=0-1&t=mAymQw1MF53e83ez-1

<img width="882" height="381" alt="Captura de pantalla 2025-10-04 a la(s) 11 32 34 p m" src="https://github.com/user-attachments/assets/5f68dbcc-166d-475c-9585-f70618f2344a" />


# Architecture
- **Architectures used in the Flutter app:**
  - **MVC** (Views, Controllers, Models)
  - **Repository** (data access abstraction over Supabase)
  - **Singleton** (To mantain only one instance of the user session)


# Business questions
1. **Which “favor” services (bringing snacks, making lines, picking up items) are most requested, and which are rarely used?**
 - **Plan:** log `delivery_requested` events with `{ category_id, category_type, favor_kind, timestamp }`.
 - **Query (Supabase SQL example):**
   ```sql
   select c.type, count(*) as total
   from deliveries d
   join categories c on c.id = d.category
   group by c.type
   order by total desc;
   ```

2. **At what times of the day do students most frequently request delivery of snacks, meals, or supplies?**
 - **Plan:** log `delivery_requested` events with `{ category_id, category_type, favor_kind, timestamp }`.
 - **Query (Supabase SQL example):**
   ```sql
   select
   case
   when c.type in ('comida_rapida','comida_casera') then 'meals'
   when c.type in ('papeleria','venta_varios')       then 'supplies'
   when c.type in ('snacks','dulces')                then 'snacks'
    else 'other'
   end as bucket,
   extract(hour from (d.time at time zone 'America/Bogota')) as hour_local,
   count(*) as total
   from deliveries d
   join categories c on c.id = d.category
   group by bucket, hour_local
   order by total desc;
   ```

3. **How many users create an account on the application per day?**
 - **Plan:** log `auth_event` with `{ user_id, event_type, timestamp } where event_type ∈ {'sign_up','login'}`.
 - **Query (Supabase SQL example):**
   ``` sql
   select
     date_trunc('day', (u.created_at at time zone 'America/Bogota')) as day_local,
     count(*) as signups
   from users u
   group by day_local
   order by day_local desc;
   ```

# Analytics Pipeline (AP)

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/952b3aa9-08ff-4edb-b228-ec0ca211cb31" />

The pipeline turns **raw app interactions** into **dashboard-ready metrics** using **Flutter + Supabase** only. It favors a simple ELT approach: *collect → store (raw) → transform (SQL) → aggregate (materialized views) → visualize*.

## Steps

1. **Instrumentation**
   - The app logs lightweight, non-PII events (e.g., `screen_view`, `delivery_requested`) with `auth_user_id` and minimal `props`.
   - Events are sent via the Supabase client.

2. **Ingestion & Storage (Supabase)**
   - Events land in an **append-only** table: `events_raw(ts, event_name, screen, props jsonb, auth_user_id)`.
   - Operational data lives in normalized tables: `deliveries`, `categories`, `users`.

3. **Transformation (SQL Views)**
   - SQL views convert JSON `props` into **typed columns** (e.g., `favor_kind`, `category_id`) and **join** with operational tables for enrichment.
   - Example views: `v_delivery_events`, `v_time_dim`, `v_category_demand`.

4. **Aggregation (Materialized Views)**
   - Heavy group-bys are precomputed for performance:
     - `mv_hourly_demand` (requests by hour & favor_kind)
     - `mv_category_popularity` (requests by category/type)

5. **Orchestration**
   - `pg_cron` **refreshes** materialized views on a schedule (e.g., hourly), keeping dashboards fast and up-to-date.

6. **Visualization**
   - Dashboards read materialized views using **Supabase Charts** (or **Metabase**) to answer business questions.

## Why this works for our questions
- Demand by favor/category → `v_delivery_events` → `mv_category_popularity`.
- Peak hours/days → `mv_hourly_demand` (+ `v_time_dim`).
- Screen usage/crash correlation (next step) → join `screen_view` with crash tool exports.


## Data source: Supabase (PostgreSQL, RLS).
- Tables relevant to Home flow:
  - `categories(id, name, type, image, selection_count, created_at, updated_at)`
  - `deliveries(id, product, category, time, address_delivery, address_pickup, price, delivery_person, buyer_person, created_at, updated_at)`
  - `users(id, name, email, type, id_type, id_number, created_at, updated_at)`


## External Services & Permissions
- **Google Maps SDK (Android)**
- API key via `<meta-data name="com.google.android.geo.API_KEY" ...>`
- Permissions: `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`
- **Supabase Flutter**
- Client initialization in `app/supabase_config.dart`
- **Kotlin team:** *(add SDKs/services used)*

## Sensor Feature
- **Device GPS**
- Permission request flow
- My-location layer enabled on the map
- Camera animation to the current position on demand (FAB)

## Entity diagram

The following diagram shows all the entities in the system:

```mermaid
classDiagram
    %% =============================
    %% MAIN CLASSES
    %% =============================

    class User {
        +int id
        +string name
        +string institutionalEmail
        +string role  // buyer, seller, courier
        +string phone
        +string passwordHash
        +string profilePicture
        +bool verified
        +createListing()
        +sendMessage()
        +placeOrder()
    }

    class Product {
        +int id
        +string name
        +string description
        +float price
        +string category
        +list~string~ tags
        +string status  // available, paused, sold
        +datetime publicationDate
        +int stock
        +updateStatus()
        +editProduct()
    }

    class Order {
        +int id
        +datetime creationDate
        +string status  // pending, confirmed, delivered, canceled
        +float total
        +string paymentMethod
        +createDelivery()
        +updateStatus()
    }

    class Delivery {
        +int id
        +string status  // assigned, on the way, completed
        +string pickupAddress
        +string deliveryAddress
        +datetime assignedAt
        +datetime deliveredAt
        +calculateDuration()
    }

    class Review {
        +int id
        +int rating  // 1-5
        +string comment
        +datetime date
    }

    class Chat {
        +int id
        +datetime startedAt
        +sendMessage()
    }

    class Message {
        +int id
        +string content
        +datetime sentAt
        +bool seen
    }

    class Payment {
        +int id
        +float amount
        +string method
        +datetime date
        +string status  // pending, completed, failed
        +processPayment()
    }

    class Category {
        +int id
        +string name
        +string description
    }

    class Notification {
        +int id
        +string type
        +string content
        +datetime date
        +bool read
    }

    %% =============================
    %% CLASS RELATIONSHIPS
    %% =============================

    User "1" --> "many" Product : publishes >
    User "1" --> "many" Order : places >
    User "1" --> "many" Review : writes >
    User "1" --> "many" Chat : participates >
    User "1" --> "many" Delivery : performs (if courier) >

    Product "1" --> "many" Review : receives >
    Product "1" --> "1" Category : belongs to >
    Order "1" --> "many" Product : contains >
    Order "1" --> "1" Payment : generates >
    Order "1" --> "1" Delivery : assigns >
    Chat "1" --> "many" Message : contains >
    Order "1" --> "1" Chat : coordinates >
    User "1" --> "many" Notification : receives >
```

The following diagram shows the entities currently implemented by both teams:

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +string role 
        +string profilePicture
        +bool verified
    }

    class Product {
        +int id
        +string name
        +string description
        +float price
        +string category
        +datetime publicationDate
        +int stock
    }

    class Category {
        +int id
        +string name
        +string description
    }

    %% Relationships
    User "1" --> "many" Product : publishes >
    Product "1" --> "1" Category : belongs to >
```

## Components diagram
```mermaid
flowchart TB
    %% ====================================
    %% FLUTTER APP
    %% ====================================
    subgraph C1["Flutter Application (MVC Architecture)"]
        direction TB

        %% LAYERS
        V1["View Layer\n(Flutter UI Widgets\nScreens & Components)"]
        C1C["Controller Layer\n(Handles user input & business logic)"]
        M1["Model Layer\n(Data models & repositories)"]

        %% CONNECTIONS INSIDE APP
        V1 --> C1C
        C1C --> M1
    end

    %% ====================================
    %% SUPABASE BACKEND
    %% ====================================
    subgraph C2["Supabase Backend"]
        direction TB
        B1["Supabase Auth\n(User authentication & session tokens)"]
        B2["Supabase Database (PostgreSQL)\nPublic schema: users, products, categories"]
    end

    %% ====================================
    %% INTERACTIONS
    %% ====================================
    M1 -->|"Supabase SDK (Dart)"| B1
    M1 -->|"Supabase SDK (Dart)"| B2

```
## Implemented Features
- **Home view UI**
- Map as background (`google_maps_flutter`)
- **Card overlay** (mock content: “Cliff Rogers”, ETA 10 mins, Deliver to “W-403”)
- **Footer** with 4 icon buttons (visual only)
- **FAB (my location)** positioned above the card and below the footer via `Stack` ordering
- **Sensor**: GPS via `geolocator`
- Requests permission, shows blue location dot, centers camera on user
- **Repository layer**
- Contracts for `CategoryRepository`, `DeliveryRepository`, `UserRepository`
- Supabase implementations using `.select()`, `.maybeSingle()`, `limit`, `order`
- **External services**
- Google Maps SDK (Android manifest key + location permissions)
- Supabase client initialized once and reused

***

# Views

## Flutter
**Welcome Page (Julian)**

<img width="374" height="619" alt="Captura de pantalla 2025-10-04 a la(s) 11 19 47 p m" src="https://github.com/user-attachments/assets/54e0860b-4f31-49df-be07-854643cb9967" />

**SignIn (Julian)**

<img width="286" height="576" alt="Captura de pantalla 2025-10-04 a la(s) 11 38 25 p m" src="https://github.com/user-attachments/assets/df820e05-4ba4-42fe-894a-4df0317645d0" />

Succesfull: 

<img width="367" height="586" alt="Captura de pantalla 2025-10-04 a la(s) 11 22 05 p m" src="https://github.com/user-attachments/assets/577774c0-273f-4cbf-afcf-8ddacc23f548" />

Failure: 

<img width="375" height="621" alt="Captura de pantalla 2025-10-04 a la(s) 11 23 07 p m" src="https://github.com/user-attachments/assets/c102fa02-f762-4f42-8074-e17b9320730f" />


**Create Account (Julian)**

<img width="288" height="614" alt="Captura de pantalla 2025-10-04 a la(s) 11 25 15 p m" src="https://github.com/user-attachments/assets/c7744c98-c523-4fb3-8ecc-629722c148ff" />


**Id/type validation (Javier)**

<img width="383" height="677" alt="Captura de pantalla 2025-10-04 a la(s) 10 50 42 p m" src="https://github.com/user-attachments/assets/0e8b552f-e8d8-4ed1-90ee-bafcace71a07" />


**Home Page Delivery (Daniel)**

![WhatsApp Image 2025-10-04 at 22 26 15_b94c0721](https://github.com/user-attachments/assets/756808c2-dc3f-40c7-91f7-bbde9855f068)

**Home Page Buyer (Javier)**

<img width="290" height="630" alt="Captura de pantalla 2025-10-04 a la(s) 11 29 38 p m" src="https://github.com/user-attachments/assets/b1245171-f2f7-4183-8e38-305197e9b753" />



## Kotlin
**Welcome Page (Maria Paula)**

<img width="1026" height="1296" alt="image" src="https://github.com/user-attachments/assets/619170a1-3f45-4953-bff4-f8fd36edeebb" />

**SignIn (Maria Paula)**

<img width="1041" height="1302" alt="image" src="https://github.com/user-attachments/assets/063d80f9-2648-4694-8ffd-23ac02e03f48" />

**Create Account (Daniel Fuentes)**

<img width="1040" height="1298" alt="image" src="https://github.com/user-attachments/assets/bf5246b3-4b4d-412d-88ce-aaebb9ebd517" />

**Id/type validation (Daniel Fuentes)**

<img width="1037" height="1293" alt="image" src="https://github.com/user-attachments/assets/c07cd1e8-a54c-4e35-ac21-773cecbcfacf" />

**Home Page Buyer (Cesar)**
<img width="1042" height="1294" alt="image" src="https://github.com/user-attachments/assets/0c5634cc-bbfd-4d8f-852a-11c297a51b45" />

**Home Page Delivery (Cesar)**
<img width="1038" height="1292" alt="image" src="https://github.com/user-attachments/assets/f160df68-6977-4249-9703-29f8bfa31197" />


## Known Limitations & Next Steps
- Footer buttons are visual; controller wiring pending.
- Repository currently covers read paths for Home; create/update flows next.
- Crash/analytics dashboards will show results after data collection.
- Authentication screens exist; complete flow + RLS policy review with team.

# Ethics video
https://uniandes-my.sharepoint.com/personal/c_avellanedac_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fc_avellanedac_uniandes_edu_co%2FDocuments%2FVideo%20Etica%20Sprint%202%20GN43%2Emov&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E84c7b024-37ab-4c22-ab68-c9b258403c81&isDarkMode=true
