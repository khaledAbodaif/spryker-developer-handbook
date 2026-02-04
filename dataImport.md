


## Data Import

The Data Import module is used to populate the database from external sources (usually **CSV** files). It uses a "Hook / steps" system where you define how each row of a file should be mapped to the database.

In Spryker, **Data Import** is split into two halves: the **Data** (Configuration/CSV) and the **Logic** (The Writer).

### Part A: The Data Structure (`/data/import`)

This folder acts as the "Storage" for your source files and the "Map" for your environments.

Plaintext

```text
data/import/
├── common/              # Common CSV files used across all environments.
├── local/               # Environment-specific configuration.
│   ├── common/          # Shared CSVs for local development.
│   └── full_import.yml  # YAML config: Defines the list and order of import plugins.
├── production/          # Production-specific configuration and CSVs.
└── [other_stages]/      # e.g., Staging, Integration, etc.
```
-   **YAML Config**: The "Master Plan." It tells Spryker which plugins to run, in what order, and which CSV file to feed into each.
### Part B: The Logic (`src/Pyz/Zed/DataImport`)

This is the "Engine" that processes the files defined in the YAML.

#### Folder Structure

Plaintext

```
Zed/DataImport/
├── Business/
│   ├── DataSet/         # DTOs/Interfaces representing a single row of data keys.
│   ├── Steps/           # The actual implementation.
│   │   └── DataImportSteps/ # Individual logic pieces (e.g., MapProductStep, SaveStep).
│   ├── [Module]Facade.php    # Entry point to trigger the import process.
│   └── [Module]Factory.php   # Orchestrates the Step Stack.
├── Communication/
│   └── Plugin/
│       └── DataImport/  # Plugins registered here act as the CLI commands.
├── [Module]Config.php             # Maps environment paths to CSV files.
└── [Module]DependencyProvider.php # Bridges Facades needed for IDs (e.g., CategoryFacade).

```