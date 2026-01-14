# Design and Implementation of Snapshots in a Backup Storage System

**Bachelor's Thesis** | ITMO University | 2025

## About

This thesis presents the design and implementation of a snapshot mechanism for **Tatlin.Backup** - a specialized backup storage system developed by Yadro. The work addresses a critical functional gap in the system by adding snapshot capabilities that allow users to:

- Create instant, immutable point-in-time copies of file system state
- Roll back to previous states in case of data corruption or accidental deletion
- Mount snapshots in read-only mode for data recovery
- Manage snapshots through a comprehensive API (create, delete, rename, list)

## Key Technical Contributions

- **Architecture**: Designed a modular system with VirtualFileSystem (VFS) component, InodeDbManager for database lifecycle, and a garbage collector for cleaning unused data extents
- **Implementation**: Built on RocksDB checkpoints for efficient copy-on-write snapshot creation
- **Language**: Implemented in Rust (~7000+ lines of code)
- **Testing**: 170+ unit and integration tests with >80% code coverage
- **Migration**: Seamless upgrade/rollback procedures between system versions

## Code Availability

The source code for this project is **proprietary** and cannot be shared publicly, as it was developed for Yadro Center for Software Development as part of the Tatlin.Backup product.

## Documents

- `thesis.pdf` - Full thesis document (in Russian)
- `presentation.pdf` - Defense presentation slides

## Author

**Taras Leontiev**
Faculty of Information Technologies and Programming
ITMO University, Saint Petersburg
