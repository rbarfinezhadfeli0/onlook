# Documentation: settings.ts

## File Metadata
- **Path**: `packages/models/src/user/settings.ts`
- **Type**: TypeScript
- **Size**: 321 bytes
- **Lines**: 16

## Source Preview

```ts
export interface UserSettings {
    id: string;
    chat: ChatSettings;
    editor: EditorSettings;
}

export interface ChatSettings {
    showSuggestions: boolean;
    autoApplyCode: boolean;
    expandCodeBlocks: boolean;
    showMiniChat: boolean;
}

export interface EditorSettings {
    shouldWarnDelete: boolean;
}
```

## Overview

File located at `packages/models/src/user/settings.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
