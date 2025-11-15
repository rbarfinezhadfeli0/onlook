# Documentation: setup.ts

## File Metadata
- **Path**: `packages/stripe/src/scripts/dev/setup.ts`
- **Type**: TypeScript
- **Size**: 299 bytes
- **Lines**: 11

## Source Preview

```ts
import { setupProduct } from './product';

if (import.meta.main) {
    console.log('Setting up product...');
    try {
        await setupProduct();
        console.log('Product setup completed successfully!');
    } catch (error) {
        console.error('Error setting up product', error);
    }
}
```

## Overview

File located at `packages/stripe/src/scripts/dev/setup.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
