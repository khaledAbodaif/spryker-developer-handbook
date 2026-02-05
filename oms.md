# OMS (Order Management System)

The **OMS (Order Management System)** is responsible for managing the lifecycle of orders and their items. It uses **State Machines** (defined in XML) to automate transitions, like moving an order from `Paid` to `Shipped`.

## Core Concepts

### 1. State

The current status of an order item (e.g., `new`, `paid`, `shipped`, `delivered`, `cancelled`).

**Example States**:
- `new`: Order just created
- `paid`: Payment received
- `shipped`: Order shipped to customer
- `delivered`: Order delivered to customer
- `cancelled`: Order cancelled

### 2. Transition

The movement from one state to another. Transitions define how orders progress through their lifecycle.

**Example Transition**:
```
paid → shipped
```

### 3. Event

The trigger for a transition. Events can be:

- **Oms-Command**: PHP logic executed during a transition (e.g., "Authorize Payment", "Send Shipping Notification")
- **Oms-Condition**: A check that must return `true` for a transition to happen (e.g., "Is Item in Stock?", "Is Payment Authorized?")
- **Manual**: Triggered by an Admin user in Zed Back Office
- **Timeout**: Triggered automatically after a specific time period

## OMS Folder Structure

OMS logic is split between the XML definition (state machine configuration) and the PHP implementation (commands and conditions).

```text
src/Pyz/Zed/Oms/
├── Communication/
│   └── Plugin/
│       └── Oms/                # Commands and Conditions created here
└── OmsDependencyProvider       # Register commands/conditions

config/Zed/oms/
└── MyProcess01.xml             # The State Machine definition (The "Map")
```