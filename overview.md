**What is Spryker?**  
Spryker is an eCommerce platform like any other, for example Shopify, Magento, BigCommerce, Bagisto, etc.  
**BUT** it’s built for **enterprise businesses**.  
**WHY?** Because it solves many problems you can find in the other platforms , it’s a PaaS (Platform as a Service), not SaaS (Software as a Service)     It gives you the platform to do whatever you want without strict limitations.
.

**Features:**
-   Strict code standards that make all developers across teams write the same code conventions
-   Modularity, open for extension, scalable , you can override any core module or create a new one without breaking any
-   OMS out of the box , order flow is fully customized
-   Acts like microservices , backend seperated frontend 
-   Fast requests (Redis, ELK, cache-first approach)
-   JSON:API standards
AI question "what is spryker features and what make it perfect fit for entrprise ecommerce that uses pims , multible sourceing , branhces around the world, thired party integration like sap , custome feature and order workflow"    

----------

## How can we use it?

-   A demo you can follow with installation steps [GITHUB](https://github.com/spryker-shop/b2c-demo-shop)
    
-   [Documentation](https://docs.spryker.com/docs/dg/dev/development-getting-started-guide)
    
-   [SAFARI](https://safari.spryker.com/) Tutorials 
    

----------
note we can attach spryker link directly 
## Tech & Dev Requirements:

-   Backend fundamentals
    
-   Propel as ORM
    
-   Redis
    
-   ELK
    
-   Familiar with module / n-tier architecture
    
-   Design patterns, SOLID, clean code principles
    
-   Docker
    
-   RabbitMQ (message queuing)
    
-   HTTP / RPC
    
-   Jenkins
    
-   Debugging (Xdebug)

# architecture and main folder structure 

```text
src/Pyz/
├── Yves/           # The Storefront: Controllers, customer layout, 
├── Zed/           # The Backend: Heavy business logic, Database access, and Admin Dashboard, 
├── Glue/           # API are REESTAPI / BackendApi
├── Client/         # Thin layer for Yves/Glue to communicate with Zed/Redis/ELK usig RBC call
└── Shared/         # Constants or DTOs schemas as xml
```

referencies stack required[https://docs.spryker.com/docs/dg/dev/architecture/technology-stack] arch[https://docs.spryker.com/docs/dg/dev/architecture/conceptual-overview] 

lets dive into each layer folder and see its structure 

- link to zed.md file
- link to glue.md file
- link to yves.md file
- link to oms.md
- link to dataImport.md file

refenrence arch convention[https://docs.spryker.com/docs/dg/dev/architecture/architectural-convention]

```mermaid

 
graph  TD

User((User)) --> Yves[Yves  -  Frontend]

User  --> Glue[Glue  -  REST  API]

subgraph "Data  Storage"

Redis[(Redis)]

ES[(Elasticsearch)]

DB[(PostgreSQL)]

end

  

Yves  --> Redis

Yves  --> ES

Glue  --> Redis

Zed[Zed  -  Backend] --> DB

Zed  -.->|Sync  Data| Redis

Zed  -.->|Index  Data| ES

Client[Client  Layer] ---  Yves
Client[Client  Layer] -.->|RBC call| Zed


Client  ---  Glue
```
### Core modules 
like any other ecommerce PAAS there is a pre built modules like , order , products , card ... that livied in vendore , lets take alook on them 


The Spryker core is split into several repositories based on their responsibility:

-   **`spryker`**: Contains the **Zed** (Backend/Back Office) logic and **Glue** (REST API) infrastructure.
    
-   **`spryker-shop`**: Contains the **Yves** (Public-facing Storefront) modules.
    
-   **`spryker-sdk`**: Tools and helpers for developers (e.g., code generation, validation).
    
-   **`spryker-eco`**: Official "Eco-system" integrations for third-party services like payment providers, marketing tools, and logistics.
While the core logic is in `vendor`, all project-specific customizations, business logic, and configurations happen inside the `src/Pyz` directory.

While the core logic is in `vendor`, all project-specific customizations, business logic, and configurations happen inside the `src/Pyz` directory. that is the place for our code 

reference to extend the core module[https://docs.spryker.com/docs/dg/dev/architecture/code-buckets]