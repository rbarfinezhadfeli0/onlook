# Onlook Repository Documentation

## Overview

This directory contains auto-generated, comprehensive documentation for the entire Onlook repository. Every file, folder, and concept has been documented, indexed, and cross-referenced.

## Quick Start

### For First-Time Visitors

1. **Start Here**: [index.md](index.md) - Main entry point with directory tree
2. **Browse Topics**: Navigate to specific folders via the index
3. **Search Keywords**: Use [keywords.md](keywords.md) to find specific terms  
4. **Read Linearly**: See [comprehensive_book.md](comprehensive_book.md) for structured reading

### For Developers

- **Understanding the Code**: Navigate to specific files via folder indexes
- **Finding APIs**: Use keyword search for function/class names
- **Understanding Architecture**: Read folder `doc.md` files for context
- **Cross-References**: Follow links between related files

## Documentation Structure

### File-Level Documentation

Every source file has two companion documentation files:

- `<filename>_docs.md` - Comprehensive documentation  
- `<filename>_kw.md` - Keyword extraction

### Folder-Level Documentation

Every folder has three documentation files:

- `index.md` - Directory listing with links
- `doc.md` - Narrative context
- `sub.md` - Merged keyword index

### Global Documentation

- **[index.md](index.md)** - Main entry point
- **[keywords.md](keywords.md)** - All keywords A-Z (~5,194+)
- **[comprehensive_book.md](comprehensive_book.md)** - Stitched book
- **[verification_report.md](verification_report.md)** - Quality metrics
- **[manifest.json](manifest.json)** - Repository metadata

## Statistics

- **Files Documented**: 1,536 / 1,536 (100%)
- **Folders Indexed**: 507 / 507 (100%)
- **Keywords Extracted**: 5,194+
- **Documentation Size**: ~460MB

## Maintenance

### When to Regenerate

- Major code changes
- Files/folders added or removed
- Repository structure changes

### How to Regenerate

Run the documentation generator with `--resume` flag to continue from checkpoints.

## License

Generated from Onlook repository (Apache 2.0 license).

---

**Generated**: 2025-11-15  
**Commit**: 74669b8c8d7a2c4f7f44ef5eec223f52051bfcda  
**Generator**: v1.0.0
