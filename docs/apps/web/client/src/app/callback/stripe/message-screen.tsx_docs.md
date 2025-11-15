# Documentation: message-screen.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/callback/stripe/message-screen.tsx`
- **Type**: TypeScript
- **Size**: 429 bytes
- **Lines**: 19

## Source Preview

```tsx

export default function MessageScreen({
    title,
    message,
    icon,
}: {
    title: string;
    message: string;
    icon: React.ReactNode;
}) {
    return (
        <div className="flex flex-col items-center justify-center h-screen gap-4">
            {icon}
            <h1 className="text-2xl font-bold">{title}</h1>
            <p className="text-lg">
                {message}
            </p>
        </div>
    );
}
```

## Overview

File located at `apps/web/client/src/app/callback/stripe/message-screen.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
