# Documentation: settings.ts

## File Metadata
- **Path**: `packages/db/src/mappers/project/settings.ts`
- **Type**: TypeScript
- **Size**: 768 bytes
- **Lines**: 20

## Source Preview

```ts
import type { ProjectSettings } from '@onlook/models';
import type { ProjectSettings as DbProjectSettings } from '../../schema';

export const fromDbProjectSettings = (dbProjectSettings: DbProjectSettings): ProjectSettings => {
    return {
        commands: {
            build: dbProjectSettings.buildCommand,
            run: dbProjectSettings.runCommand,
            install: dbProjectSettings.installCommand,
        }
    };
};

export const toDbProjectSettings = (projectId: string, projectSettings: ProjectSettings): DbProjectSettings => {
    return {
        projectId,
        buildCommand: projectSettings.commands.build ?? '',
        runCommand: projectSettings.commands.run ?? '',
        installCommand: projectSettings.commands.install ?? ''
    };
};
```

## Overview

File located at `packages/db/src/mappers/project/settings.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
