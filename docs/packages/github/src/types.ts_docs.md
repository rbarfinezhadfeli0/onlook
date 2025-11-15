# Documentation: types.ts

## File Metadata
- **Path**: `packages/github/src/types.ts`
- **Type**: TypeScript
- **Size**: 436 bytes
- **Lines**: 21

## Source Preview

```ts
export interface GitHubOrganization {
    id: number;
    login: string;
    avatar_url: string;
    description?: string;
}

export interface GitHubRepository {
    id: number;
    name: string;
    full_name: string;
    description?: string;
    private: boolean;
    default_branch: string;
    clone_url: string;
    html_url: string;
    updated_at: string;
    owner: {
        login: string;
        avatar_url: string;
    };
}
```

## Overview

File located at `packages/github/src/types.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
