# Documentation: keys.ts

## File Metadata
- **Path**: `apps/web/client/src/i18n/keys.ts`
- **Type**: TypeScript
- **Size**: 881 bytes
- **Lines**: 26

## Source Preview

```ts
import en from '../../messages/en.json';

export type MessageKeyPaths = MessagePaths<typeof en>;

export const transKeys = buildPaths(en) as MessageKeyPaths;

function buildPaths(obj: Record<string, any>, prefix = ''): any {
    const result: Record<string, any> = {};
    for (const key of Object.keys(obj)) {
        const path = prefix ? `${prefix}.${key}` : key;
        const value = (obj as Record<string, any>)[key];
        if (typeof value === 'object' && !Array.isArray(value)) {
            result[key] = buildPaths(value, path);
        } else {
            result[key] = path;
        }
    }
    return result;
}

export type MessagePaths<T, Prefix extends string = ''> = {
    [K in keyof T]: T[K] extends string
    ? `${Prefix}${Extract<K, string>}`
    : T[K] extends Record<string, any>
    ? MessagePaths<T[K], `${Prefix}${Extract<K, string>}.`>
    : never;
};
```

## Overview

File located at `apps/web/client/src/i18n/keys.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
