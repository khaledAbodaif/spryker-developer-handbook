# Zed Module

The **Zed** module is Spryker's backend layer responsible for handling database operations and core business logic. It's the "brain" of your eCommerce platform, managing everything from product management to order processing.

## Overview

Zed modules are located in `src/Pyz/Zed/[EntityName]` and are divided into three distinct layers: **Communication**, **Business**, and **Persistence**. This separation ensures that logic is easy to test, maintain, and extend.

## Zed Internal Structure

### Three-Layer Architecture

```mermaid
graph LR
    C[Communication Layer] --> B[Business Layer]
    B --> P[Persistence Layer]
    P --> DB[(Database)]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
```

| Layer | Responsibility | Rules |
|-------|---------------|-------|
| **Communication** | Entry points: Controllers for RPC calls | **No logic allowed.** It must delegate immediately to the Business layer. |
| **Business** | The "Brain": Contains Facades, Factories, Reader and Writer | This is the only place where business logic lives. It doesn't know about the DB. |
| **Persistence** | Data access: Repositories (reading) and Mappers | Only layer allowed to touch the Database/Propel entities. |

### Folder Structure

```text
Zed/[EntityName]/
├── Business/
│   ├── [Module]BusinessFactory.php  # Instantiates Business classes and injects dependencies
│   ├── [Module]Facade.php           # The ONLY entry point to the Business layer
│   ├── Reader/                      # Logic specifically for reading/calculating data
│   └── Writer/                      # Logic specifically for creating, updating, or deleting data
├── Communication/
│   ├── Controller/                  # Handles HTTP requests for the Gateway (RPC internal calls)
├── Persistence/
│   ├── Propel/                      
│   │   ├── Schema/                  # schema.xml files defining DB tables
│   │   └── Mapper/                  # Converts Propel Entities to Spryker Transfers (and vice versa)
│   ├── [Module]Repository.php       # Read from DB using Propel Query Objects
│   ├── [Module]EntityManager.php    # "Write/Delete" operations (Saving/Deleting Entities)
│   └── [Module]PersistenceFactory.php
```

## Back Office Module (Dashboard) Internal Structure

In Spryker, we follow the **"Clean Backend"** rule: logic goes in `Entity`, and dashboard UI goes in `EntityGui`.

```mermaid
graph LR
    User((Admin User)) --> GuiModule[ProductGui Module]
    GuiModule -->|Calls Zed Facade| EntityModule[Product Module]
    EntityModule -->|Writes| DB[(Database)]
    
    style GuiModule fill:#e1f5fe,stroke:#01579b
    style EntityModule fill:#fff3e0,stroke:#ef6c00
```

### Folder Structure

```text
Zed/[Entity]Gui/
├── Communication/
│   ├── Controller/      # CRUD controllers for the Back Office
│   ├── Form/            # Forms and DataProviders
│   ├── Table/           # DataTables for listing entities
│   └── ...
├── [Entity]GuiConfig.php             # UI-specific constants (e.g., default table length)
└── [Entity]GuiDependencyProvider.php # The "Bridge" to fetch the [Entity] Facade
```

### Module Separation

- **`[Entity]` Module**: Contains the "Source of Truth"—database schemas, business logic, Facades, and API resources. It should **never** contain HTML or Twig templates.

- **`[Entity]Gui` Module**: Contains the "User Experience"—Back Office controllers, forms, and tables. It talks to the `[Entity]` module's Facade to perform actions.

## Important Zed Rules

### 1. The Facade Rule

**If Module A wants to talk to Module B, it MUST go through Module B's Facade.** Never call a Service or a Repository from another module directly.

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

### 2. Factory Pattern

Classes are **never** instantiated with `new` in controllers or services. We use the **Factory** to handle instantiation and dependency injection.

### 3. Dependency Provider

External dependencies (like a different module's facade) are "bridged" into the current module via the `DependencyProvider`.

## Best Practices

1. **Always use Facades**: Never bypass the Facade layer when communicating between modules
2. **Keep Communication layer thin**: Controllers should only delegate to Business layer
3. **Business logic in Business layer**: Never put business logic in Communication or Persistence layers
4. **Use Transfer Objects**: Always use Transfer Objects for data passing between layers
5. **Separate Entity and EntityGui**: Keep business logic separate from UI logic

## Useful Commands

```bash
# Generate Propel models from schema.xml
docker/sdk console propel:model:install

# Generate Transfer Objects from XML schemas
docker/sdk console transfer:generate

# Clear Zed cache
docker/sdk console cache:empty-all

```
