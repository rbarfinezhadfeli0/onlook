# Documentation: vitest.setup.ts

## File Metadata
- **Path**: `apps/web/client/.storybook/vitest.setup.ts`
- **Type**: TypeScript
- **Size**: 454 bytes
- **Lines**: 6

## Source Preview

```ts
import * as a11yAddonAnnotations from "@storybook/addon-a11y/preview";
import { setProjectAnnotations } from '@storybook/nextjs-vite';
import * as projectAnnotations from './preview';

// This is an important step to apply the right configuration when testing your stories.
// More info at: https://storybook.js.org/docs/api/portable-stories/portable-stories-vitest#setprojectannotations
setProjectAnnotations([a11yAddonAnnotations, projectAnnotations]);
```

## Overview

File located at `apps/web/client/.storybook/vitest.setup.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
