# Spryker Framework Overview

## What is Spryker?

Spryker is an eCommerce platform similar to Shopify, Magento, BigCommerce, Bagisto, and others. However, **it's specifically built for enterprise businesses**.

### Why Spryker for Enterprise?

Spryker solves many problems found in other platforms. It's a **PaaS (Platform as a Service)**, not SaaS (Software as a Service), which gives you complete control over the platform without strict limitations.

### Key Features

- **Strict Code Standards**: Ensures all developers across teams follow the same code conventions
- **Modularity**: Open for extension and scalable - you can override any core module or create new ones without breaking existing functionality
- **Built-in OMS**: Order Management System with fully customizable order workflows
- **Microservices Architecture**: Backend and frontend are completely separated
- **Performance Optimized**: Fast requests using Redis, ELK (Elasticsearch), and a cache-first approach
- **JSON:API Standards**: Modern, standardized API architecture
- **Enterprise-Ready**: Perfect fit for enterprise eCommerce that uses:
  - PIMs (Product Information Management)
  - Multiple sourcing strategies
  - Global branches and operations
  - Third-party integrations (e.g., SAP)
  - Custom features and order workflows

## Getting Started

### Learning Resources

- **[B2C Demo Shop](https://github.com/spryker-shop/b2c-demo-shop)**: Follow the installation steps and explore a working example
- **[Official Documentation](https://docs.spryker.com/docs/dg/dev/development-getting-started-guide)**: Comprehensive development guide
- **[Spryker Safari](https://safari.spryker.com/)**: Video tutorials and training materials

## Technology & Development Requirements

Before diving into Spryker development, you should be familiar with:

- **Backend Fundamentals**: Strong understanding of PHP and object-oriented programming
- **Propel ORM**: Object-Relational Mapping framework used by Spryker
- **Redis**: In-memory data structure store for caching
- **ELK Stack**: Elasticsearch, Logstash, and Kibana for search and logging
- **Module Architecture**: Understanding of modular/n-tier architecture patterns
- **Design Patterns**: SOLID principles and clean code practices
- **Docker**: Containerization platform for local development
- **RabbitMQ**: Message queuing system for asynchronous processing
- **HTTP/RPC**: Understanding of HTTP protocols and Remote Procedure Calls
- **Jenkins**: CI/CD pipeline automation
- **Debugging**: Xdebug for PHP debugging

## Architecture and Main Folder Structure

Spryker follows a modular architecture where all project-specific code lives in `src/Pyz/`. Here's the main structure:

```text
src/Pyz/
├── Yves/           # The Storefront: Controllers, customer layout, Twig templates
├── Zed/            # The Backend: Heavy business logic, Database access, and Admin Dashboard
├── Glue/           # API Layer: REST API / Backend API
├── Client/         # Thin layer for Yves/Glue to communicate with Zed/Redis/ELK using RPC calls
└── Shared/         # Constants or DTOs schemas as XML
```

### Understanding Each Layer

Let's dive into each layer and explore its structure:

- **[Zed Module](zed.md)** - Backend business logic and database layer
- **[Glue Module](glue.md)** - REST API and Backend API layer
- **[Yves Module](yves.md)** - Frontend storefront layer
- **[OMS (Order Management System)](oms.md)** - Order lifecycle management
- **[Data Import](dataImport.md)** - Importing data from external sources

### Reference Documentation

- [Technology Stack](https://docs.spryker.com/docs/dg/dev/architecture/technology-stack)
- [Conceptual Overview](https://docs.spryker.com/docs/dg/dev/architecture/conceptual-overview)
- [Architectural Conventions](https://docs.spryker.com/docs/dg/dev/architecture/architectural-convention)

## Architecture Diagram

```mermaid
graph TD
    User((User)) --> Yves[Yves - Frontend]
    User --> Glue[Glue - REST API]
    
    subgraph "Data Storage"
        Redis[(Redis)]
        ES[(Elasticsearch)]
        DB[(PostgreSQL)]
    end
    
    Yves --> Redis
    Yves --> ES
    Glue --> Redis
    Zed[Zed - Backend] --> DB
    Zed -.->|Sync Data| Redis
    Zed -.->|Index Data| ES
    Client[Client Layer] --- Yves
    Client[Client Layer] -.->|RPC call| Zed
    Client --- Glue
```

## Core Modules

Like any other eCommerce PaaS platform, Spryker comes with pre-built modules (order, products, cart, etc.) that live in the `vendor` directory. These modules provide the foundation for your eCommerce platform.

### Spryker Repository Structure

The Spryker core is split into several repositories based on their responsibility:

- **`spryker`**: Contains the **Zed** (Backend/Back Office) logic and **Glue** (REST API) infrastructure
- **`spryker-shop`**: Contains the **Yves** (Public-facing Storefront) modules
- **`spryker-sdk`**: Tools and helpers for developers (e.g., code generation, validation)
- **`spryker-eco`**: Official "Eco-system" integrations for third-party services like payment providers, marketing tools, and logistics

### Project-Specific Code

While the core logic lives in `vendor`, **all project-specific customizations, business logic, and configurations happen inside the `src/Pyz` directory**. This is where your team's code lives.

### Extending Core Modules

To learn how to extend and customize core modules, see: [Code Buckets](https://docs.spryker.com/docs/dg/dev/architecture/code-buckets)
