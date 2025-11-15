# Documentation: expected.json

## File Metadata
- **Path**: `packages/fonts/test/data/font-extractors/migrate-fonts-from-layout/simple-layout/expected.json`
- **Type**: JSON
- **Size**: 826 bytes
- **Lines**: 27

## Source Preview

```json
{
    "layoutContent": "import React from 'react';\nexport default function Layout({\n  children\n}: {\n  children: React.ReactNode;\n}) {\n  return <html className=\"\">\n            <body className=\"\">{children}</body>\n        </html>;\n}",
    "fonts": [
        {
            "id": "inter",
            "family": "Inter",
            "type": "google",
            "subsets": [
                "latin"
            ],
            "weight": [
                "400",
                "700"
            ],
            "styles": [],
            "variable": "--font-inter"
        },
        {
            "id": "customFont",
            "family": "customFont",
            "type": "local",
            "subsets": [],
            "weight": [],
            "styles": [],
            "variable": "--font-custom"
        }
    ]
}
```

## Overview

File located at `packages/fonts/test/data/font-extractors/migrate-fonts-from-layout/simple-layout/expected.json` in the Onlook repository.

---
**Generated**: 2025-11-15
