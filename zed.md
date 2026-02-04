


## Zed Module 
### Core Module Internal Structure

this module cover dealing with db and handle main backend functionality in `src/Pyz/Zed/[EntityName]` is divided into three distinct layers: **Communication**, **Business**, and **Persistence**. This separation ensures that logic is easy to test and maintain.


```mermaid
graph LR
    C[Communication Layer] --> B[Business Layer]
    B --> P[Persistence Layer]
    P --> DB[(Database)]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px

```

|Layer | Responsibility | Rules |
|--|--|--|
| Communication | Entry points: Controllers for RBC calles | **No logic allowed.** It must delegate immediately to the Business layer. |
|Business|The "Brain": Contains Facades, Factories , Reader and Writer.|This is the only place where business logic lives. It doesn't know about the DB.|
|Persistence|Data access: Repositories (reading) and Mappers.|Only layer allowed to touch the Database/Propel entities.
```
Zed/[EntityName]/
├── Business/
│   ├── [Module]BusinessFactory.php  # Instantiates Business classes and injects dependencies.
│   ├── [Module]Facade.php           # The ONLY entry point to the Business layer.
│   ├── Reader/                      # Logic specifically for reading/calculating data.
│   └── Writer/                      # Logic specifically for creating, updating, or deleting data.
├── Communication/
│   ├── Controller/                  # Handles HTTP requests for the Gatway (rbc internal call).
├── Persistence/
│   ├── Propel/                      
│   │   ├── Schema/                  # schema.xml files defining DB tables.
│   │   └── Mapper/                  # Converts Propel Entities to Spryker Transfers (and vice versa).
│   ├── [Module]Repository.php       # read from DB using Propel Query Objects.
│   ├── [Module]EntityManager.php    # "Write/Delete" operations (Saving/Deleting Entities).
│   └── [Module]PersistenceFactory.php
```

### backoffice Module (dashboard) Internal Structure
In Spryker, we follow the "Clean Backend" rule: logic goes in `Entity`, and dashboard UI goes in `EntityGui`.

```mermaid
graph LR
    User((Admin User)) --> GuiModule[ProductGui Module]
    GuiModule -->|Calls Zed Facade| EntityModule[Product Module]
    EntityModule -->|Writes| DB[(Database)]
    
    style GuiModule fill:#e1f5fe,stroke:#01579b
    style EntityModule fill:#fff3e0,stroke:#ef6c00
   ```
```text
Zed/[Entity]Gui/
├── Communication/
│   ├── Controller/      # CRUD controllers for the Back Office.
│   ├── Form/            # Forms and DataProviders.
│   ├── Table/           # DataTables for listing entities.
│   └── ...
├── [Entity]GuiConfig.php             # UI-specific constants (e.g., default table length).
└── [Entity]GuiDependencyProvider.php # The "Bridge" to fetch the [Entity] Facade.
 
```
### Important Zed Notes

-   **`[Entity]` Module**: Contains the "Source of Truth"—database schemas, business logic, Facades, and API resources. It should never contain HTML or Twig.

    
-   **`[Entity]Gui` Module**: Contains the "User Experience"—Back Office controllers, forms, and tables. It talks to the `[Entity]` module's Facade to perform actions.
-
1.  **The Facade Rule**: If Module A wants to talk to Module B, it **must** go through Module B's Facade. Never call a Service or a Repository from another module directly.
    
2.  **Factory Pattern**: Classes are never instantiated with `new` in controllers or services. We use the **Factory** to handle instantiation and dependency injection.
    
3.  **Dependency Provider**: External dependencies (like a different module's facade) are "bridged" into the current module via the `DependencyProvider`.
```mermaid
graph LR
    subgraph "EntityGui Module"
        DP[DependencyProvider] -- provides --> FacadeBridge[EntityFacade]
        FacadeBridge -- injected into --> Factory[CommunicationFactory]
        Factory -- creates --> Controller
    end

    subgraph "Entity Module"
        Facade[EntityFacade]
    end

    DP -.->|Look up| Facade
    ```