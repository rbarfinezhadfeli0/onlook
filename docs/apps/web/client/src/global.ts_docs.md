# Documentation: global.ts

## File Metadata
- **Path**: `apps/web/client/src/global.ts`
- **Type**: TypeScript
- **Size**: 215 bytes
- **Lines**: 9

## Source Preview

```ts
import { Language } from '@onlook/constants';
import messages from '../messages/en.json';

declare module 'next-intl' {
    interface AppConfig {
        Locale: Language;
        Messages: typeof messages;
    }
}
```

## Overview

File located at `apps/web/client/src/global.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
