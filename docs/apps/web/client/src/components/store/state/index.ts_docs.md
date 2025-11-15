# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/state/index.ts`
- **Type**: TypeScript
- **Size**: 248 bytes
- **Lines**: 6

## Source Preview

```ts
import { createContext, useContext } from 'react';
import { StateManager } from './manager';

const stateManager = new StateManager();
const StateContext = createContext(stateManager);
export const useStateManager = () => useContext(StateContext);
```

## Overview

File located at `apps/web/client/src/components/store/state/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
