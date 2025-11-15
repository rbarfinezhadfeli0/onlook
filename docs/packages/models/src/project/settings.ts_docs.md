# Documentation: settings.ts

## File Metadata
- **Path**: `packages/models/src/project/settings.ts`
- **Type**: TypeScript
- **Size**: 248 bytes
- **Lines**: 13

## Source Preview

```ts
import type { Commands } from './command';

export interface ProjectSettings {
    commands: Commands;
}

export const DEFAULT_PROJECT_SETTINGS: ProjectSettings = {
    commands: {
        build: '',
        run: '',
        install: '',
    },
};
```

## Overview

File located at `packages/models/src/project/settings.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
