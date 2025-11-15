# Documentation: product-price.ts

## File Metadata
- **Path**: `packages/stripe/src/scripts/production/product-price.ts`
- **Type**: TypeScript
- **Size**: 633 bytes
- **Lines**: 19

## Source Preview

```ts
import { createStripeClient } from '../../client';
import { createProProductWithPrices } from '../dev/product';

const createProductionProduct = async () => {
    const stripe = createStripeClient();
    const { product, priceMap } = await createProProductWithPrices(stripe);
    console.log('Product created:', product);
    console.log('Price map:', priceMap);
}

if (import.meta.main) {
    console.log('Setting up product...');
    try {
        await createProductionProduct();
        console.log('Product setup completed successfully!');
    } catch (error) {
        console.error('Error setting up product', error);
    }
}
```

## Overview

File located at `packages/stripe/src/scripts/production/product-price.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
