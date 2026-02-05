# Yves Module

**Yves** is Spryker's public-facing storefront layer. It's designed to be lightning-fast by strictly separating from the database and communicating with **Redis** and **Elasticsearch** (via the Client layer) to serve pages in milliseconds.

## Overview

Yves is the customer-facing frontend of your Spryker store. It handles all user interactions, product browsing, cart management, and checkout processes.

> **Important:** Yves **never** connects to the Database (PostgreSQL/MySQL). It only communicates with the **Client** layer to fetch data from Key-Value storage (Redis) or Search (Elasticsearch).

## Key Characteristics

- **Database-Free**: No direct database access for optimal performance
- **Cache-First**: Uses Redis for fast data retrieval
- **Search-Optimized**: Leverages Elasticsearch for product search
- **Atomic Design**: Follows atomic design principles for component structure
- **Twig Templates**: Uses Twig templating engine for rendering

## Architecture Flow

```mermaid
graph LR
    User((Customer)) --> Yves[Yves Controller]
    Yves -->|Request / DTO| Client[Client Layer]
    Client -->|Fetch| Redis[(Redis / ES)]
    Redis -->|Data| Client
    Client -->|Transfer Object| Yves
    Yves -->|Render| Twig[Twig Template]
    Twig --> User
```

## Folder Structure

```text
Yves/[Module]Page/
├── Controller/          # Handles HTTP requests
├── Plugin/              # Router plugins for URL routing
├── Theme/
│   └── default/         # The theme name
│       ├── components/  # Atomic Design: Molecules and Organisms
│       └── views/       # Full page layouts
├── [Module]PageFactory.php  # Instantiates Yves-side Models and injects the Client
├── [Module]PageConfig.php   # Frontend-specific configurations (e.g., image sizes)
└── [Module]PageDependencyProvider.php # Bridge to the Client layer
```

## Atomic Design Structure

Yves uses [Atomic Design](https://atomicdesign.bradfrost.com/chapter-2/) principles for organizing components:

- **Atoms**: Basic building blocks (buttons, inputs, labels)
- **Molecules**: Simple combinations of atoms (search form, product card)
- **Organisms**: Complex UI components (header, product list, footer)
- **Templates**: Page-level layouts
- **Pages**: Specific instances of templates

## Communication Pattern

### Yves → Client → Redis/Elasticsearch

1. **User Request**: Customer visits a page (e.g., product listing)
2. **Controller**: Yves controller receives the HTTP request
3. **Client Call**: Controller calls Client layer methods
4. **Data Retrieval**: Client fetches data from Redis or Elasticsearch
5. **Transfer Object**: Data is returned as a Transfer Object
6. **Template Rendering**: Twig template renders the page with data


## Performance Considerations

### Why No Database Access?

- **Speed**: Redis and Elasticsearch are optimized for fast reads
- **Scalability**: Can handle high traffic without database bottlenecks
- **Caching**: Data is pre-processed and cached for instant retrieval
- **Separation**: Keeps frontend concerns separate from backend logic

### Data Synchronization

Data flows from Zed → Redis/Elasticsearch → Yves:
1. Zed writes to the database
2. Data is synchronized to Redis/Elasticsearch
3. Yves reads from cache/search indexes

## Best Practices

1. **Never access database directly**: Always use Client layer
2. **Use Transfer Objects**: Always work with Transfer Objects, not raw data
3. **Keep controllers thin**: Delegate to Client layer immediately
4. **Follow Atomic Design**: Organize components using atomic design principles
5. **Cache-aware**: Be aware that data comes from cache, so updates may have delays
6. **Error handling**: Handle cases where Client layer returns empty or error responses

## Common Use Cases

- **Product Browsing**: Display products from Elasticsearch
- **Cart Management**: Store cart data in Redis via Client
- **Search**: Use Elasticsearch for product search
- **User Sessions**: Manage user sessions through Redis
- **Content Pages**: Render static/dynamic content pages

## Useful Commands

```bash
# Clear Yves cache
docker/sdk console cache:empty-all

# Clear Redis cache
docker/sdk console cache:redis:flush

# Build frontend assets
docker/sdk cli => npm run build

# Watch frontend assets (development)
docker/sdk cli => npm run watch

# Generate Transfer Objects (needed for Yves)
docker/sdk console transfer:generate

# Warm up cache
docker/sdk cache:warm-up
```

