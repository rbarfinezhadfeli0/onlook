# Documentation: server.ts

## File Metadata
- **Path**: `apps/web/client/src/utils/analytics/server.ts`
- **Type**: TypeScript
- **Size**: 921 bytes
- **Lines**: 31

## Source Preview

```ts
import { env } from "@/env";
import { PostHog, type EventMessage } from "posthog-node";

class PostHogSingleton {
    private static instance: PostHog | null = null;
    private constructor() { }

    public static getInstance(): PostHog | null {
        if (!env.NEXT_PUBLIC_POSTHOG_KEY) {
            console.warn('PostHog key not found');
            return null;
        }
        if (!PostHogSingleton.instance) {
            PostHogSingleton.instance = new PostHog(env.NEXT_PUBLIC_POSTHOG_KEY, {
                host: env.NEXT_PUBLIC_POSTHOG_HOST,
                flushAt: 1,
                flushInterval: 0,
            });
        }
        return PostHogSingleton.instance;
    }
}

const client = PostHogSingleton.getInstance();

export const trackEvent = (props: EventMessage) => {
    try {
        client?.capture(props);
    } catch (error) {
        console.error('Error tracking event:', error);
    }
};
```

## Overview

File located at `apps/web/client/src/utils/analytics/server.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
