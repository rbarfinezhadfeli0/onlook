# Documentation: grep.ts

## File Metadata
- **Path**: `packages/ai/src/tools/classes/grep.ts`
- **Type**: TypeScript
- **Size**: 15502 bytes
- **Lines**: 413

## Source Preview

```ts
import { Icons } from '@onlook/ui/icons';
import type { EditorEngine } from '@onlook/web-client/src/components/store/editor/engine';
import { z } from 'zod';
import { ClientTool } from '../models/client';
import {
    addFindExclusions,
    escapeForShell,
    getFileTypePattern
} from '../shared/helpers/cli';
import { BRANCH_ID_SCHEMA } from '../shared/type';

interface GrepResult {
    success: boolean;
    output: string;
    error?: string;
    isEmpty: boolean;
    wasTruncated: boolean;
}


export class GrepTool extends ClientTool {
    static readonly toolName = 'grep';
    static readonly description = 'Search for patterns in files using grep';
    static readonly parameters = z.object({
        pattern: z.string().describe('The regular expression pattern to search for in file contents'),
        path: z
            .string()
            .optional()
            .describe('File or directory to search in (defaults to current working directory)'),
        glob: z
            .string()
            .optional()
            .describe('Glob pattern to filter files (e.g. "*.js", "*.{ts,tsx}")'),
        type: z
            .string()
            .optional()
            .describe(
                'File type to search (e.g., js, py, rust, go, java, etc.) More efficient than glob for standard file types',
            ),
        output_mode: z
            .enum(['content', 'files_with_matches', 'count'])
            .optional()
            .default('files_with_matches')
            .describe(
                'Output mode: "content" shows matching lines, "files_with_matches" shows file paths, "count" shows match counts',
            ),
        '-i': z.boolean().optional().describe('Case insensitive search'),
        '-n': z
            .boolean()
            .optional()
            .describe('Show line numbers in output (requires output_mode: "content")'),
        '-A': z
            .number()
            .optional()
            .describe('Number of lines to show after each match (requires output_mode: "content")'),
        '-B': z
            .number()
            .optional()
            .describe('Number of lines to show before each match (requires output_mode: "content")'),
        '-C': z
            .number()
            .optional()
            .describe(
                'Number of lines to show before and after each match (requires output_mode: "content")',
            ),
        multiline: z
            .boolean()
            .optional()
            .describe('Enable multiline mode where . matches newlines and patterns can span lines'),
        head_limit: z.number().optional().describe('Limit output to first N lines/entries'),
        branchId: BRANCH_ID_SCHEMA,
    });
    static readonly icon = Icons.MagnifyingGlass;

    async handle(args: z.infer<typeof GrepTool.parameters>, editorEngine: EditorEngine): Promise<string> {
        try {
            const sandbox = editorEngine.branches.getSandboxById(args.branchId);
            if (!sandbox) {
                return `Error: Sandbox not found for branch ID: ${args.branchId}`;
            }

            const searchPath = args.path || '.';

            // Enhanced input validation
            const validationError = await validateGrepInputs(args.pattern, searchPath, args, sandbox);
            if (validationError) {
                return validationError;
            }

            // Build and execute grep command
            const result = await executeGrepSearch(sandbox, searchPath, args);

            if (!result.success && result.error) {
                return result.error;
            }

            return await processGrepResults(result, args.pattern, searchPath, args);

        } catch (error) {
            return `Error: ${error instanceof Error ? error.message : String(error)}`;
```

## Overview

File located at `packages/ai/src/tools/classes/grep.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
