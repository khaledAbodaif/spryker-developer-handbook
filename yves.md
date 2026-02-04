## Yves Module 
**Yves -- the user frontend** is designed to be lightning-fast. To achieve this, it is strictly separated from the database. It communicates with **Redis** and **Elasticsearch** (via the Client) to serve pages in milliseconds.

yves uses [atomic](https://atomicdesign.bradfrost.com/chapter-2/) design 
> **Important:** Yves **never** connects to the Database (PostgreSQL/MySQL). It only communicates with the **Client** layer to fetch data from Key-Value storage (Redis) or Search (Elasticsearch).
> 
### structure
```text
Yves/[Module]Page/
├── Controller/          # Handles HTTP requests.
├── Plugin/              # Router.
├── Theme/
│   └── default/         # The theme name.
│       ├── components/  # Atomic Design: Molecules and Organisms.
│       └── views/       # Full page layouts.
├── [Module]PageFactory.php  # Instantiates Yves-side Models and injects the Client.
├── [Module]PageConfig.php   # Frontend-specific configurations (e.g., image sizes).
└── [Module]PageDependencyProvider.php # Bridge to the Client.
```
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
  