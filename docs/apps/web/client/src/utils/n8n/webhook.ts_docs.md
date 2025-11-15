# Documentation: webhook.ts

## File Metadata
- **Path**: `apps/web/client/src/utils/n8n/webhook.ts`
- **Type**: TypeScript
- **Size**: 985 bytes
- **Lines**: 35

## Source Preview

```ts
import { env } from '@/env';

export async function callUserWebhook(user: {
    email: string | null;
    firstName: string;
    lastName: string;
    source: string;
    subscribed: boolean;
}) {
    const WEBHOOK_URL = env.N8N_WEBHOOK_URL;
    const API_KEY = env.N8N_API_KEY;

    if (!WEBHOOK_URL || !API_KEY) {
        console.warn('N8N_WEBHOOK_URL or N8N_API_KEY is not set, skipping user webhook');
        return;
    }

    try {
        await fetch(WEBHOOK_URL, {
            method: 'POST',
            headers: {
                'n8n-api-key': API_KEY,
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                email: user.email,
                firstName: user.firstName,
                lastName: user.lastName,
                source: user.source,
                subscribed: user.subscribed,
            }),
        });
    } catch (error) {
        console.error('Failed to call user webhook', error);
    }
}
```

## Overview

File located at `apps/web/client/src/utils/n8n/webhook.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
