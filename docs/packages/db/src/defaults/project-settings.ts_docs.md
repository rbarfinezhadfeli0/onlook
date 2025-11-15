# Documentation: project-settings.ts

## File Metadata
- **Path**: `packages/db/src/defaults/project-settings.ts`
- **Type**: TypeScript
- **Size**: 418 bytes
- **Lines**: 11

## Source Preview

```ts
import { DefaultSettings } from '@onlook/constants';
import type { ProjectSettings as DbProjectSettings } from '@onlook/db';

export const createDefaultProjectSettings = (projectId: string): DbProjectSettings => {
    return {
        projectId,
        buildCommand: DefaultSettings.COMMANDS.build,
        runCommand: DefaultSettings.COMMANDS.run,
        installCommand: DefaultSettings.COMMANDS.install,
    };
};
```

## Overview

File located at `packages/db/src/defaults/project-settings.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
