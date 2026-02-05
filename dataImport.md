# Data Import

The **Data Import** module is used to populate the database from external sources (usually **CSV** files). It uses a "Hook/Steps" system where you define how each row of a file should be mapped to the database.

## Overview

Data Import in Spryker is split into two halves:

1. **The Data Structure** (`/data/import`): Configuration and CSV files
2. **The Logic** (`src/Pyz/Zed/DataImport`): The processing engine

This separation allows you to easily manage different data sets for different environments while keeping the import logic centralized.

## Part A: The Data Structure (`/data/import`)

This folder acts as the "Storage" for your source files and the "Map" for your environments.

### Folder Structure

```text
data/import/
├── common/              # Common CSV files used across all environments
├── local/               # Environment-specific configuration
│   ├── common/          # Shared CSVs for local development
│   └── full_import.yml  # YAML config: Defines the list and order of import plugins
├── production/          # Production-specific configuration and CSVs
└── [other_stages]/      # e.g., Staging, Integration, etc.
```

### YAML Configuration

The YAML config file (e.g., `full_import.yml`) is the "Master Plan." It tells Spryker:
- Which plugins to run
- In what order to run them
- Which CSV file to feed into each plugin

## Part B: The Logic (`src/Pyz/Zed/DataImport`)

This is the "Engine" that processes the files defined in the YAML configuration.

### Folder Structure

```text
Zed/DataImport/
├── Business/
│   ├── DataSet/         # DTOs/Interfaces representing a single row of data keys
│   ├── Steps/           # The actual implementation
│   │   └── DataImportSteps/ # Individual logic pieces (e.g., MapProductStep, SaveStep)
│   ├── [Module]Facade.php    # Entry point to trigger the import process
│   └── [Module]Factory.php   # Orchestrates the Step Stack
├── Communication/
│   └── Plugin/
│       └── DataImport/  # Plugins registered here act as the CLI commands
├── [Module]Config.php             # Maps environment paths to CSV files
└── [Module]DependencyProvider.php # Bridges Facades needed for IDs (e.g., CategoryFacade)
```

## Best Practices

1. **Separate data from logic**: Keep CSV files separate from import code
2. **Use environment-specific configs**: Different CSV files for different environments
3. **Validate early**: Validate data in early steps to fail fast
4. **Handle errors gracefully**: Log errors and continue processing when possible
5. **Use transactions**: Wrap imports in transactions for data consistency

## Common Use Cases

- **Product Import**: Import product catalogs from PIM systems
- **Category Import**: Import category hierarchies
- **Price Import**: Import pricing data from ERP systems
- **Customer Import**: Migrate customers from legacy systems
- **Inventory Import**: Sync inventory levels from WMS
- **Content Import**: Import CMS content and translations

## Error Handling

Data Import provides detailed error reporting:

- **Success Count**: Number of rows successfully imported
- **Error Count**: Number of rows that failed
- **Error Messages**: Detailed error messages for each failure
- **Validation Errors**: Field-level validation errors


### Useful Commands

```bash
# Import products
spryker/sdk console data:import:product

# Import all (based on full_import.yml)
spryker/sdk console data:import

# Check all commands
spryker/sdk console data:dump
```
