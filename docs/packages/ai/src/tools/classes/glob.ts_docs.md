# Documentation: glob.ts

## File Metadata
- **Path**: `packages/ai/src/tools/classes/glob.ts`
- **Type**: TypeScript
- **Size**: 11337 bytes
- **Lines**: 307

## Source Preview

```ts
import { Icons } from '@onlook/ui/icons';
import type { EditorEngine } from '@onlook/web-client/src/components/store/editor/engine';
import { z } from 'zod';
import { ClientTool } from '../models/client';
import {
    addFindExclusions,
    buildShellExclusionPattern,
    filterExcludedPaths
} from '../shared/helpers/cli';
import { BRANCH_ID_SCHEMA } from '../shared/type';

interface GlobResult {
    success: boolean;
    output: string;
    method: 'bash' | 'sh' | 'find';
}

export class GlobTool extends ClientTool {
    static readonly toolName = 'glob';
    static readonly description = 'Search for files using glob patterns';
    static readonly parameters = z.object({
        pattern: z
            .string()
            .describe('The glob pattern to match files against (e.g., "**/*.js", "src/**/*.ts")'),
        path: z
            .string()
            .optional()
            .describe(
                'The directory to search in. If not specified, the current working directory will be used. Must be a valid directory path if provided.',
            ),
        branchId: BRANCH_ID_SCHEMA,
    });
    static readonly icon = Icons.MagnifyingGlass;

    async handle(args: z.infer<typeof GlobTool.parameters>, editorEngine: EditorEngine): Promise<string> {
        try {
            const sandbox = editorEngine.branches.getSandboxById(args.branchId);
            if (!sandbox) {
                return `Error: Sandbox not found for branch ID: ${args.branchId}`;
            }

            const searchPath = args.path || '.';
            const pattern = args.pattern;

            // Enhanced input validation
            const validationError = await validateInputs(pattern, searchPath, sandbox);
            if (validationError) {
                return validationError;
            }

            // Try different approaches in order of preference
            const result = await tryGlobApproaches(sandbox, searchPath, pattern);

            if (!result.success) {
                return `No files found matching pattern "${pattern}" in path "${searchPath}"`;
            }

            return await processAndFormatResults(result.output, pattern, searchPath, result.method);

        } catch (error) {
            return `Error: ${error instanceof Error ? error.message : String(error)}`;
        }
    }

    static getLabel(input?: z.infer<typeof GlobTool.parameters>): string {
        if (input?.pattern) {
            const truncatedPattern = input.pattern.length > 30
                ? input.pattern.substring(0, 30) + '...'
                : input.pattern;
            return 'Searching for ' + truncatedPattern;
        }
        return 'Searching';
    }
}


async function tryGlobApproaches(sandbox: any, searchPath: string, pattern: string): Promise<GlobResult> {
    // Phase 1: Try bash with extended globbing (best option)
    const bashResult = await tryBashGlob(sandbox, searchPath, pattern);
    if (bashResult.success && bashResult.output.trim()) {
        return bashResult;
    }

    // Phase 2: Try POSIX sh fallback for simpler patterns
    if (!pattern.includes('**') && !pattern.includes('{') && !pattern.includes('}')) {
        const shResult = await tryShGlob(sandbox, searchPath, pattern);
        if (shResult.success && shResult.output.trim()) {
            return shResult;
        }
    }

    // Phase 3: Find command fallback
    const findResult = await tryFindGlob(sandbox, searchPath, pattern);
    return findResult;
}

async function tryBashGlob(sandbox: any, searchPath: string, pattern: string): Promise<GlobResult> {
    try {
        const fullPattern = buildFullPattern(searchPath, pattern);
        const exclusions = buildShellExclusionPattern();
```

## Overview

File located at `packages/ai/src/tools/classes/glob.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
