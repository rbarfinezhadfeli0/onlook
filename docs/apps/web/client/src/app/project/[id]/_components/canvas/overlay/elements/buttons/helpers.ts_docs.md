# Documentation: helpers.ts

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/buttons/helpers.ts`
- **Type**: TypeScript
- **Size**: 422 bytes
- **Lines**: 21

## Source Preview

```ts
export interface InputState {
    value: string;
    isInputting: boolean;
    isMultiline: boolean;
    isSubmitting: boolean;
}

export const DEFAULT_INPUT_STATE: InputState = {
    value: '',
    isInputting: false,
    isMultiline: false,
    isSubmitting: false,
};

export const DIMENSIONS = {
    singleLineHeight: 32,
    minInputWidth: 280,
    buttonHeight: 36,
    multiLineRows: 4,
    minCharsToSubmit: 4,
};
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/buttons/helpers.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
