# Documentation: id.ts

## File Metadata
- **Path**: `packages/utility/src/id.ts`
- **Type**: TypeScript
- **Size**: 959 bytes
- **Lines**: 33

## Source Preview

```ts
import { customAlphabet } from 'nanoid';

export const VALID_DATA_ATTR_CHARS = 'abcdefghijklmnopqrstuvwxyz0123456789-._:';

const generateCustomId = customAlphabet(VALID_DATA_ATTR_CHARS, 7);

export function createDomId(): string {
    return `odid-${generateCustomId()}`;
}

export function createOid(): string {
    return `${generateCustomId()}`;
}

/**
 * Shortens a UUID; maintains uniqueness probabilistically (collisions are possible).
 */
export function shortenUuid(uuid: string, maxLength: number): string {
    let hash = 0;
    for (let i = 0; i < uuid.length; i++) {
        const char = uuid.charCodeAt(i);
        hash = (hash << 5) - hash + char;
    }

    // Convert to base36 (alphanumeric) for compact representation
    const base36 = Math.abs(hash).toString(36);

    // Pad with leading zeros if needed
    const padded = base36.padStart(maxLength, '0');

    // Truncate if longer than maxLength
    return padded.slice(-maxLength);
}
```

## Overview

File located at `packages/utility/src/id.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
