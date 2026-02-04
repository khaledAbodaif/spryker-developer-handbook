


### Glue Module
**Glue the  api module** is Spryker's headless entry point. It follows the **[JSON:API](https://jsonapi.org/format/1.0/#:~:text=JSON:API%20is%20a%20specification,transmitted%20between%20clients%20and%20servers.)*
Just like Yves, Glue is decoupled from the database , Glue has to typs EntityRestApi for public apis and EntityBackendApi this responsible for third parties or the services that need to deal with zed directly so the backend api uses zed facade and rest uses client(redis/elk) and offoucrse they seperated to 2 diffrent modules

### Folder Structure
```text
Glue/[Module]RestApi/
├── Controller/           # Resource Controllers 
├── Plugin/               # Router and transfer request to DTO.
├── Processor/            # The "Business Logic" of Glue.
│   ├── Mapper/           # Maps from requestDTO to Client/Facade accepted DTO
│   ├── Builder/           # maps from facade/client resturned DTO to api Response DTO.
│   ├── Reader/           # Logic for GET requests.
│   └── Creator/           # Logic for Create requests.
│   └──....
├── [Module]RestApiConfig.php             # Defines resource types and error codes, pagination configs .
├── [Module]RestApiFactory.php            # Instantiates Processors and Mappers.
└── [Module]RestApiDependencyProvider.php # Bridges Clients or Facades.
``` 

```mermaid
graph  TD
ClientApp((Mobile/SPA)) -->|HTTP  Request| Glue[Glue  Application]

Glue  -->|Routing| Plugin[ResourceRoutePlugin]
Plugin  -->|Delegate| Controller[ResourceController]

Controller  -->|Call| Processor[Processor  Reader/Writer]
subgraph "Data  Sources"

Processor  -->|Rest| Store[(Redis / ES)]

Processor  -.->|Backend| ZedFacade[Zed  Facade]

end
Processor  -->|Map  Data| Mapper[RestMapper]
Mapper  -->|RestResponse| Controller
Controller  -->|JSON:API| ClientApp
```