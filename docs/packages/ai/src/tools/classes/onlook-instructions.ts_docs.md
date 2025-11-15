# Documentation: onlook-instructions.ts

## File Metadata
- **Path**: `packages/ai/src/tools/classes/onlook-instructions.ts`
- **Type**: TypeScript
- **Size**: 866 bytes
- **Lines**: 19

## Source Preview

```ts
import { Icons } from '@onlook/ui/icons';
import type { EditorEngine } from '@onlook/web-client/src/components/store/editor/engine';
import { z } from 'zod';
import { ONLOOK_INSTRUCTIONS } from '../../prompt/constants';
import { ClientTool } from '../models/client';

export class OnlookInstructionsTool extends ClientTool {
    static readonly toolName = 'onlook_instructions';
    static readonly description = 'Get Onlook-specific instructions and guidelines';
    static readonly parameters = z.object({});
    static readonly icon = Icons.OnlookLogo;

    async handle(_input: z.infer<typeof OnlookInstructionsTool.parameters>, _editorEngine: EditorEngine): Promise<string> {
        return ONLOOK_INSTRUCTIONS;
    }

    static getLabel(input?: z.infer<typeof OnlookInstructionsTool.parameters>): string {
        return 'Reading Onlook instructions';
    }
}
```

## Overview

File located at `packages/ai/src/tools/classes/onlook-instructions.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
