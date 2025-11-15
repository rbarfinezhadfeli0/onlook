# Documentation: client.ts

## File Metadata
- **Path**: `packages/stripe/src/client.ts`
- **Type**: TypeScript
- **Size**: 368 bytes
- **Lines**: 12

## Source Preview

```ts
import { config } from 'dotenv';
import Stripe from 'stripe';

config({ path: '../.env' });

export const createStripeClient = (secretKey?: string) => {
    const apiKey = secretKey || process.env.STRIPE_SECRET_KEY;
    if (!apiKey) {
        throw new Error('STRIPE_SECRET_KEY is not set');
    }
    return new Stripe(apiKey, { apiVersion: '2025-08-27.basil' });
};
```

## Overview

File located at `packages/stripe/src/client.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
