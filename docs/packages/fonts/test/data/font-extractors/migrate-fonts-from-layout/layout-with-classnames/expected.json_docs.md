# Documentation: expected.json

## File Metadata
- **Path**: `packages/fonts/test/data/font-extractors/migrate-fonts-from-layout/layout-with-classnames/expected.json`
- **Type**: JSON
- **Size**: 926 bytes
- **Lines**: 18

## Source Preview

```json
{
    "layoutContent": "import React from 'react';\nexport default function Layout({\n  children\n}: {\n  children: React.ReactNode;\n}) {\n  return <html className=\"bg-white\">\n            <body className=\"min-h-screen text-gray-900\">\n                <div className=\"container mx-auto\">\n                    <header className=\"header-style\">\n                        <h1 className=\"\">Title</h1>\n                    </header>\n                    <main className=\"main-content px-4\">{children}</main>\n                </div>\n            </body>\n        </html>;\n}",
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
        }
    ]
}
```

## Overview

File located at `packages/fonts/test/data/font-extractors/migrate-fonts-from-layout/layout-with-classnames/expected.json` in the Onlook repository.

---
**Generated**: 2025-11-15
