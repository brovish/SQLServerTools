# Repository Restructuring - Migration Guide

## Overview

The repository has been restructured to support modular development and clearer separation of concerns. This document describes the changes and provides a migration guide.

## What Changed

### Directory Structure

The repository has been reorganized from a flat structure with prefixed directories to a hierarchical structure under `src/`:

**Before:**
```
SQL-Server-Common-Info/
SQL-Server-Data-Model-Info/
SQL-Server-Databases-Info/
SQL-Server-Statistics/
SQL-Server-Indexes/
SQL-Server-Perfomance/
...
```

**After:**
```
src/
├── common-info/
├── data-model-info/
├── databases-info/
├── statistics/
├── indexes/
├── performance/
└── ...
docs/
tools/
```

### Directory Name Mapping

| Old Name | New Name |
|----------|----------|
| `SQL-Server-Common-Info` | `src/common-info` |
| `SQL-Server-Data-Model-Info` | `src/data-model-info` |
| `SQL-Server-Databases-Info` | `src/databases-info` |
| `SQL-Server-Statistics` | `src/statistics` |
| `SQL-Server-Indexes` | `src/indexes` |
| `SQL-Server-File-Groups` | `src/file-groups` |
| `SQL-Server-Partitioned-Tables-and-Indexes` | `src/partitioned-tables-indexes` |
| `SQL-Server-Perfomance` | `src/performance` (typo fixed) |
| `SQL-Server-Backup-Info` | `src/backup-info` |
| `SQL-Server-Maintenance` | `src/maintenance` |
| `1С-Extended-Database-Settings-Maintenance` | `src/oneC-extended-settings` |
| `SQL-Server-BCP` | `src/bcp` |
| `SQL-Server-AlwaysOn` | `src/alwayson` |
| `SQL-Server-Diagnostics` | `src/diagnostics` |
| `SQL-Server-FullText-Search` | `src/fulltext-search` |
| `SQL-Server-Replication` | `src/replication` |

### New Directories

- **`docs/`** - High-level documentation, guides, and tutorials
- **`tools/`** - Helper scripts and utilities
- **`src/`** - All SQL scripts organized by module

### Files Added

- `.gitignore` - Standard ignore patterns for the repository
- `README.md` files in each module directory for better documentation
- `docs/README.md` - Documentation directory overview
- `tools/README.md` - Tools directory overview

## Benefits

1. **Clearer Organization**: All SQL scripts are now under `src/` with consistent naming
2. **ASCII-only Names**: Directory names no longer contain non-ASCII characters
3. **Modular Structure**: Each module is self-contained with its own documentation
4. **Separation of Concerns**: Code, documentation, and tools are clearly separated
5. **Fixed Typo**: "Perfomance" corrected to "performance"
6. **Better Navigation**: README files at multiple levels help users find what they need

## File History

All files were moved using `git mv` to preserve file history. You can still view the full history of any file using:

```bash
git log --follow -- src/performance/file.sql
```

## Impact on References

- Update any bookmarks or documentation that referenced old paths
- Scripts should continue to work as-is (they contain SQL, not file paths)
- External documentation may need path updates

## Verification

Total files preserved:
- **102 SQL files** - All scripts migrated successfully
- **200+ total files** - Including documentation, images, and other resources
- **25 README files** - Documentation at various levels

## Questions?

If you have questions about the new structure, please refer to:
- [Main README](../README.md) - Overview of the repository
- [Source README](../src/README.md) - Overview of all modules
- Individual module READMEs - Specific module documentation
