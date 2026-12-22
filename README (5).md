# UML Architecture Mapping

Design of a users and orders backend with a modular router.

## 1. Class Diagram
```mermaid
classDiagram
    class Controller {
        <<interface>>
        +register(Router router) void
    }
    class Router {
        -Map routes
        +add(method, path, handler) void
        +handle(Request req) String
    }
    class UserController {
        +register(Router router) void
    }
    class OrderController {
        +register(Router router) void
    }
    class Guards {
        <<utility>>
        +loggedIn(next) Function
        +adminOnly(next) Function
        +hasBody(next) Function
    }
    class Request {
        <<record>>
        +String method
        +String path
        +String role
        +String body
    }
    Controller <|.. UserController
    Controller <|.. OrderController
    Router ..> Controller : registers
    Router ..> Request : handles
    UserController ..> Guards : uses
    OrderController ..> Guards : uses
```

## 2. Entity Relationship Diagram
Proposed database design (the Task 1 code does not use a database).
```mermaid
erDiagram
    ROLE ||--o{ USER : "assigned to"
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "appears in"
    ROLE {
        int role_id PK
        string name
    }
    USER {
        int user_id PK
        int role_id FK
        string name
        string email UK
    }
    ORDER {
        int order_id PK
        int user_id FK
        datetime created_at
        string status
    }
    ORDER_ITEM {
        int order_id PK, FK
        int product_id PK, FK
        int quantity
    }
    PRODUCT {
        int product_id PK
        string name
        decimal price
    }
```

## 3. Sequence Diagram: Place an Order
```mermaid
sequenceDiagram
    actor Client
    participant Router
    participant Guards
    participant Handler as Order handler
    participant DB as Database (proposed)
    Client->>Router: POST /orders
    Router->>Guards: loggedIn(request)
    alt no role
        Guards-->>Client: 401 Login required
    else logged in
        Guards->>Guards: hasBody(request)
        alt body is blank
            Guards-->>Client: 400 Body required
        else valid
            Guards->>Handler: apply(request)
            Handler->>DB: save order
            DB-->>Handler: saved
            Handler-->>Client: 201 Order placed
        end
    end
```
