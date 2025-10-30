# Repository Structure Reference

## Quick Navigation

This document provides a quick reference to the repository structure and what you'll find in each module.

## Root Directory

```
.
├── .gitignore          # Git ignore patterns
├── LICENSE             # Repository license
├── README.md           # Main documentation
├── docs/               # Documentation directory
│   ├── README.md       # Documentation overview
│   ├── MIGRATION.md    # Migration guide from old structure
│   └── STRUCTURE.md    # This file
├── src/                # All SQL scripts organized by module
│   └── [modules]       # See modules section below
└── tools/              # Helper scripts and utilities
    └── README.md       # Tools overview
```

## Source Modules (`src/`)

### Core Information
- **common-info/** - General server and instance information
  - Server configuration, connections, uptime, linked servers

- **databases-info/** - Database-specific information
  - Database files, properties, size, configuration

- **data-model-info/** - Data model and schema information
  - Tables, columns, dependencies, stored procedures, functions, views

### Statistics & Indexes
- **statistics/** - Statistics management
  - Statistics status, incremental statistics, update scripts

- **indexes/** - Index management and optimization
  - Fragmentation analysis, missing indexes, unused indexes, maintenance

### Storage Management
- **file-groups/** - File group management
  - File group information and operations

- **partitioned-tables-indexes/** - Table and index partitioning
  - Partitioning scripts and examples

### Performance & Diagnostics
- **performance/** - Performance tuning and optimization
  - Query analysis, CPU/IO monitoring, wait statistics, cache usage

- **diagnostics/** - Diagnostics and troubleshooting
  - Extended Events, Performance Counters

### Operations
- **backup-info/** - Backup and restore information
  - Backup history, status, verification

- **maintenance/** - Database maintenance
  - Maintenance plans, jobs, cleanup scripts

### Advanced Features
- **alwayson/** - High Availability and AlwaysOn
  - AlwaysOn configuration, WSFC setup, monitoring

- **replication/** - Replication management
  - Replication monitoring and configuration

- **fulltext-search/** - Full-text search
  - Full-text configuration and maintenance

### Tools & Utilities
- **bcp/** - Bulk Copy Program (BCP) utilities
  - Bulk import/export scripts

- **oneC-extended-settings/** - 1C:Enterprise extensions
  - Custom tools for 1C:Enterprise database management
  - Custom indexes, compression, file groups

## File Organization

Each module contains:
- **README.md** - Module documentation and overview
- **\*.sql** - SQL scripts (may have Cyrillic names)
- **subdirectories/** - Related sub-modules or examples
- **media/** - Images and diagrams (in some modules)

## Total Assets

- **16 modules** - Organized by functionality
- **102 SQL scripts** - Core T-SQL scripts
- **200+ files** - Including documentation, images, examples
- **25 README files** - Documentation at various levels

## Finding What You Need

1. **Start with the main README.md** - Overview and links to all modules
2. **Browse src/ modules** - Each module focuses on a specific area
3. **Check module READMEs** - Detailed information about each module's contents
4. **Use git log --follow** - View full file history including pre-restructuring

## Contributing

When adding new scripts:
1. Place them in the appropriate module directory
2. Use descriptive filenames (Russian or English)
3. Update the module's README if adding significant functionality
4. Follow existing code style and patterns
