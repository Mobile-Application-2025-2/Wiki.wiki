# Business questions

The business questions that were answered are:
- Which is the view with the most crashes and how it affect user experience?
- Which “favor” services (e.g., bringing snacks, making lines, picking up items) are most requested, and which are rarely used?
- At what times of the day do students most frequently request delivery of snacks, meals, or supplies?

# Analytics Pipeline (AP)

>[!important]
> Please update this section!

# Architecture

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

# Views

## Flutter

**Home Page Delivery (Daniel)**

![WhatsApp Image 2025-10-04 at 22 26 15_b94c0721](https://github.com/user-attachments/assets/756808c2-dc3f-40c7-91f7-bbde9855f068)

## Kotlin
** Welcome Page (Maria Paula) **

** SignIn (Maria Paula) **

** Create Account (Daniel) **

** Type of user (Daniel) **

** Home Page Delivery (Cesar) **

** Home Page Buyer (Cesar) **
 
# Ethics video

>[!important]
> Please update this section!

