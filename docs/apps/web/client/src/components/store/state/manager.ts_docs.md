# Documentation: manager.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/state/manager.ts`
- **Type**: TypeScript
- **Size**: 323 bytes
- **Lines**: 11

## Source Preview

```ts
import { SettingsTabValue } from '@onlook/models';
import { makeAutoObservable } from 'mobx';

export class StateManager {
    isSubscriptionModalOpen = false;
    isSettingsModalOpen = false;
    settingsTab: SettingsTabValue | string = SettingsTabValue.SITE;

    constructor() {
        makeAutoObservable(this);
    }
}
```

## Overview

File located at `apps/web/client/src/components/store/state/manager.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
