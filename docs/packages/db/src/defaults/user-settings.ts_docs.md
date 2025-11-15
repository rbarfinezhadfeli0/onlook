# Documentation: user-settings.ts

## File Metadata
- **Path**: `packages/db/src/defaults/user-settings.ts`
- **Type**: TypeScript
- **Size**: 649 bytes
- **Lines**: 15

## Source Preview

```ts
import { DefaultSettings } from '@onlook/constants';
import type { UserSettings as DbUserSettings } from '@onlook/db';
import { v4 as uuid } from 'uuid';

export const createDefaultUserSettings = (userId: string): DbUserSettings => {
    return {
        id: uuid(),
        userId,
        autoApplyCode: DefaultSettings.CHAT_SETTINGS.autoApplyCode,
        expandCodeBlocks: DefaultSettings.CHAT_SETTINGS.expandCodeBlocks,
        showSuggestions: DefaultSettings.CHAT_SETTINGS.showSuggestions,
        showMiniChat: DefaultSettings.CHAT_SETTINGS.showMiniChat,
        shouldWarnDelete: DefaultSettings.EDITOR_SETTINGS.shouldWarnDelete,
    };
};
```

## Overview

File located at `packages/db/src/defaults/user-settings.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
