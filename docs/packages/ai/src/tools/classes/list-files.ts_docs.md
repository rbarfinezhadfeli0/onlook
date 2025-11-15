# Documentation: list-files.ts

## File Metadata
- **Path**: `packages/ai/src/tools/classes/list-files.ts`
- **Type**: TypeScript
- **Size**: 6127 bytes
- **Lines**: 144

## Source Preview

```ts
import { Icons } from '@onlook/ui/icons';
import type { EditorEngine } from '@onlook/web-client/src/components/store/editor/engine';
import { z } from 'zod';
import { ClientTool } from '../models/client';
import { isCommandAvailable, resolveDirectoryPath, safeRunCommand } from '../shared/helpers/files';
import { BRANCH_ID_SCHEMA } from '../shared/type';

export class ListFilesTool extends ClientTool {
    static readonly toolName = 'list_files';
    static readonly description = 'List files and directories in a specified path. Supports both absolute and relative paths with fuzzy matching. Can filter by type and exclude patterns. Returns file paths with type information (file/directory). Only lists immediate children (non-recursive).';
    static readonly parameters = z.object({
        path: z
            .string()
            .optional()
            .describe(
                'The directory path to list files from. Can be absolute or relative. If not specified, uses current working directory. Supports fuzzy path matching if exact path is not found.',
            ),
        show_hidden: z
            .boolean()
            .optional()
            .default(false)
            .describe('Whether to include hidden files and directories (starting with .)'),
        file_types_only: z
            .boolean()
            .optional()
            .default(false)
            .describe('Whether to only return files (exclude directories)'),
        ignore: z
            .array(z.string())
            .optional()
            .describe('Array of glob patterns to ignore (e.g., ["node_modules", "*.log", ".git"])'),
        branchId: BRANCH_ID_SCHEMA,
    });
    static readonly icon = Icons.ListBullet;

    async handle(
        args: z.infer<typeof ListFilesTool.parameters>,
        editorEngine: EditorEngine,
    ): Promise<{ path: string; type: 'file' | 'directory'; size?: number; modified?: string }[]> {
        const sandbox = editorEngine.branches.getSandboxById(args.branchId);
        if (!sandbox) {
            throw new Error(`Sandbox not found for branch ID: ${args.branchId}`);
        }

        try {
            // Resolve the directory path with fuzzy matching support
            const resolvedPath = await resolveDirectoryPath(args.path, sandbox);

            // Check if find command is available
            const hasFindCommand = await isCommandAvailable(sandbox, 'find');

            let result: { success: boolean; output: string; isReliable: boolean };

            if (hasFindCommand) {
                // Build the find command based on parameters
                let findCommand = `find "${resolvedPath}"`;

                // Always use non-recursive behavior (maxdepth 1)
                findCommand += ' -maxdepth 1';

                // Filter by type if specified
                if (args.file_types_only) {
                    findCommand += ' -type f';
                } else {
                    findCommand += ' -type f -o -type d';
                }

                // Handle hidden files
                if (!args.show_hidden) {
                    findCommand += ' ! -name ".*"';
                }

                // Add ignore patterns
                if (args.ignore && args.ignore.length > 0) {
                    for (const pattern of args.ignore) {
                        findCommand += ` ! -path "*/${pattern}" ! -name "${pattern}"`;
                    }
                }

                // Add formatting to get file info
                findCommand += ' -printf "%p|%y|%s|%TY-%Tm-%Td %TH:%TM\\n"';

                result = await safeRunCommand(sandbox, findCommand);
            } else {
                result = { success: false, output: '', isReliable: false };
            }

            if (!result.success) {
                // Fallback to the original method if find command fails or unavailable
                const fallbackResult = await sandbox.readDir(resolvedPath);
                if (!fallbackResult) {
                    throw new Error(`Cannot list directory: ${resolvedPath}`);
                }
                return fallbackResult.map((file: any) => ({
                    path: file.name,
                    type: file.type,
                }));
            }

            if (!result.output.trim()) {
```

## Overview

File located at `packages/ai/src/tools/classes/list-files.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
