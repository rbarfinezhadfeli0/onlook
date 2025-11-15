# Documentation: highlight-text.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/_components/select/highlight-text.tsx`
- **Type**: TypeScript
- **Size**: 653 bytes
- **Lines**: 20

## Source Preview

```tsx
'use client';

export function HighlightText({ text, searchQuery }: { text: string; searchQuery: string }) {
    if (!searchQuery) return <>{text}</>;
    const safe = searchQuery.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
    const parts = text.split(new RegExp(`(${safe})`, 'gi'));
    return (
        <>
            {parts.map((part, index) =>
                part.toLowerCase() === searchQuery.toLowerCase() ? (
                    <span key={index} className="font-medium text-foreground">
                        {part}
                    </span>
                ) : (
                    part
                )
            )}
        </>
    );
}
```

## Overview

File located at `apps/web/client/src/app/projects/_components/select/highlight-text.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
