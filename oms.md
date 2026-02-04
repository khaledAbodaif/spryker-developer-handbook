


## OMS (Order Management System)

The OMS is responsible for the life cycle of an order and its items. It uses **State Machines** (defined in XML) to automate transitions, like moving an order from `Paid` to `Shipped`.

### Core Concepts

1.  **State**: The current status of an order item (e.g., `new`, `paid`, `shipped`).
    
2.  **Transition**: The movement from one state to another.
    
3.  **Event**: The trigger for a transition. Events can be:
    
    -   **Oms-Command**: PHP logic executed during a transition (e.g., "Authorize Payment").
        
    -   **Oms-Condition**: A check that must return `true` for a transition to happen (e.g., "Is Item in Stock?").
        
    -   **Manual**: Triggered by an Admin in Zed.
        
    -   **Timeout**: Triggered automatically after a specific time.
        

### OMS Folder Structure

OMS logic is usually split between the XML definition and the PHP implementation in a dedicated module (or `Oms` itself).

```text
src/Pyz/Zed/Oms/
├── Communication/
│   └── Plugin/
│       └── Oms/                # Commands and Conditions registered here.
└── OmsDependencyProvider       # Register commands/conditions

config/Zed/oms/
└── MyProcess01.xml             # The State Machine definition (The "Map").
```