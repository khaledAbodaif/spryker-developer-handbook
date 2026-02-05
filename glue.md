# Glue Module

**Glue** is Spryker's API module and headless entry point. It follows the **[JSON:API](https://jsonapi.org/format/1.0/)** specification, providing RESTful APIs for mobile applications, SPAs (Single Page Applications), and third-party integrations.

## Overview

Just like Yves, Glue is decoupled from the database. However, Glue has two distinct API types:

- **EntityRestApi**: Public APIs for frontend applications (mobile apps, SPAs)
- **EntityBackendApi**: Backend APIs for third-party services or systems that need to interact with Zed directly

### Key Differences

| API Type | Data Source | Use Case |
|----------|-------------|----------|
| **RestApi** | Client (Redis/Elasticsearch) | Public-facing APIs for customer applications |
| **BackendApi** | Zed Facades (Database) | Third-party integrations, admin tools, services |

## Architecture Flow

```mermaid
graph TD
ClientApp((Mobile/SPA)) -->|HTTP Request| Glue[Glue Application]

Glue -->|Routing| Plugin[ResourceRoutePlugin]
Plugin -->|Delegate| Controller[ResourceController]

Controller -->|Call| Processor[Processor Reader/Writer]
subgraph "Data Sources"
Processor -->|Rest| Store[(Redis / ES)]
Processor -.->|Backend| ZedFacade[Zed Facade]
end
Processor -->|Map Data| Mapper[RestMapper]
Mapper -->|RestResponse| Controller
Controller -->|JSON:API| ClientApp
```

## Folder Structure

```text
Glue/[Module]RestApi/
├── Controller/           # Resource Controllers (handle HTTP requests)
├── Plugin/               # Router plugins (transfer request to DTO)
├── Processor/            # The "Business Logic" of Glue
│   ├── Mapper/           # Maps from requestDTO to Client/Facade accepted DTO
│   ├── Builder/          # Maps from facade/client returned DTO to API Response DTO
│   ├── Reader/           # Logic for GET requests
│   ├── Creator/          # Logic for Create requests
│   ├── Updater/          # Logic for Update requests
│   └── Deleter/          # Logic for Delete requests
├── [Module]RestApiConfig.php             # Defines resource types, error codes, pagination configs
├── [Module]RestApiFactory.php            # Instantiates Processors and Mappers
└── [Module]RestApiDependencyProvider.php # Bridges Clients or Facades
```

## Request Flow

### 1. Routing
- **ResourceRoutePlugin**: Defines URL patterns and HTTP methods
- Routes requests to appropriate controllers

### 2. Controller
- Receives HTTP request
- Validates request format
- Delegates to Processor

### 3. Processor
- **Reader**: Handles GET requests (fetching data)
- **Creator**: Handles POST requests (creating resources)
- **Updater**: Handles PATCH/PUT requests (updating resources)
- **Deleter**: Handles DELETE requests (removing resources)

### 4. Data Source
- **RestApi**: Uses Client layer (Redis/Elasticsearch)
- **BackendApi**: Uses Zed Facades (direct database access)

### 5. Mapping
- **Mapper**: Converts request DTOs to internal DTOs
- **Builder**: Converts internal DTOs to JSON:API response format

### 6. Response
- Returns JSON:API compliant response
- Includes proper status codes and error handling

## JSON:API Compliance

Glue follows the JSON:API specification, which means:

- **Consistent Structure**: All responses follow the same format
- **Resource Objects**: Data is returned as resource objects with `type` and `id`
- **Relationships**: Related resources are included or linked
- **Error Format**: Errors follow JSON:API error format
- **Pagination**: Standard pagination using `links` object

### Example Response

```json
{
  "data": {
    "type": "products",
    "id": "123",
    "attributes": {
      "name": "Product Name",
      "price": 99.99
    },
    "relationships": {
      "categories": {
        "data": [
          {"type": "categories", "id": "1"}
        ]
      }
    }
  },
  "included": [
    {
      "type": "categories",
      "id": "1",
      "attributes": {
        "name": "Electronics"
      }
    }
  ]
}
```


## Best Practices

1. **Follow JSON:API**: Always return JSON:API compliant responses
2. **Use appropriate API type**: Choose RestApi for public APIs, BackendApi for integrations
3. **Keep controllers thin**: Delegate to Processors immediately
4. **Proper error handling**: Return appropriate HTTP status codes and error messages
5. **Use Transfer Objects**: Always work with Transfer Objects
6. **Version your APIs**: Consider API versioning for breaking changes
7. **Document endpoints**: Use OpenAPI/Swagger for API documentation
