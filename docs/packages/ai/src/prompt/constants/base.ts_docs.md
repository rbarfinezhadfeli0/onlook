# Documentation: base.ts

## File Metadata
- **Path**: `packages/ai/src/prompt/constants/base.ts`
- **Type**: TypeScript
- **Size**: 276 bytes
- **Lines**: 12

## Source Preview

```ts
import { PROJECT_ROOT_SIGNATURE } from './signatures';

const language = 'the same language they are using';

const projectRootPrefix = `The project root is: ${PROJECT_ROOT_SIGNATURE}`;

const BASE_PROMPTS = {
    language,
    projectRootPrefix,
};

export { BASE_PROMPTS };
```

## Overview

File located at `packages/ai/src/prompt/constants/base.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
