# Documentation: language.ts

## File Metadata
- **Path**: `packages/constants/src/language.ts`
- **Type**: TypeScript
- **Size**: 327 bytes
- **Lines**: 13

## Source Preview

```ts
export enum Language {
    English = 'en',
    Japanese = 'ja',
    Chinese = 'zh',
    Korean = 'ko',
}

export const LANGUAGE_DISPLAY_NAMES: Record<Language, string> = {
    [Language.English]: 'English',
    [Language.Japanese]: '日本語',
    [Language.Chinese]: '中文',
    [Language.Korean]: '한국어',
} as const;
```

## Overview

File located at `packages/constants/src/language.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
