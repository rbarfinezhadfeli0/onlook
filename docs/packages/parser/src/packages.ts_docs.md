# Documentation: packages.ts

## File Metadata
- **Path**: `packages/parser/src/packages.ts`
- **Type**: TypeScript
- **Size**: 417 bytes
- **Lines**: 12

## Source Preview

```ts
import { packages } from '@babel/standalone';

import type { GeneratorOptions } from '@babel/generator';
import type { NodePath } from '@babel/traverse';
import type * as T from '@babel/types';

export const { parse } = packages.parser;
export const { generate } = packages.generator;
export const traverse = packages.traverse.default;
export const t = packages.types;

export type { T, NodePath, GeneratorOptions };
```

## Overview

File located at `packages/parser/src/packages.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
