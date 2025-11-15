# Documentation: use-font-loader.tsx

## File Metadata
- **Path**: `apps/web/client/src/hooks/use-font-loader.tsx`
- **Type**: TypeScript
- **Size**: 759 bytes
- **Lines**: 24

## Source Preview

```tsx
const injectedFonts = new Set<string>();

export function ensureFontLoaded(raw?: string): string | null {
  if (!raw || typeof document === "undefined") return null;

  const fontFamily = raw
    .split(",")[0]
    ?.trim()
    .replace(/^['"]|['"]$/g, "")
    .replace(/^_+|_Fallback_[\da-z]+$|_[\da-z]+$/gi, "")
    .replace(/_/g, " ")
    .trim();

  if (!fontFamily || injectedFonts.has(fontFamily)) return fontFamily || null;

  const apiName = encodeURIComponent(fontFamily).replace(/%20/g, "+");
  const link = document.createElement("link");

  link.rel = "stylesheet";
  link.href = `https://fonts.googleapis.com/css2?family=${apiName}:wght@400;700&display=swap`;
  document.head.append(link);
  injectedFonts.add(fontFamily);

  return fontFamily;
}
```

## Overview

File located at `apps/web/client/src/hooks/use-font-loader.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
