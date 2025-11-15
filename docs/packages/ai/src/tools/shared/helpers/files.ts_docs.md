# Documentation: files.ts

## File Metadata
- **Path**: `packages/ai/src/tools/shared/helpers/files.ts`
- **Type**: TypeScript
- **Size**: 8973 bytes
- **Lines**: 198

## Source Preview

```ts
import type { CodeFileSystem } from "@onlook/file-system";
import type { EditorEngine } from "@onlook/web-client/src/components/store/editor/engine";
import type { SandboxManager } from "@onlook/web-client/src/components/store/editor/sandbox";

export async function getFileSystem(branchId: string, editorEngine: EditorEngine): Promise<CodeFileSystem> {
    const fileSystem = editorEngine.branches.getBranchDataById(branchId)?.codeEditor;
    if (!fileSystem) {
        throw new Error(`Cannot get file system for branch ${branchId}: file system not found`);
    }
    await fileSystem.initialize();
    return fileSystem;
}

export async function resolveDirectoryPath(inputPath: string | undefined, sandbox: SandboxManager): Promise<string> {
    if (!inputPath) {
        // Get current working directory
        const pwdResult = await safeRunCommand(sandbox, 'pwd', '.');
        return pwdResult.success ? pwdResult.output.trim() : '.';
    }

    const resolved = await resolvePath(inputPath, sandbox);
    if (resolved.path) {
        // Verify it's a directory
        const hasTestCommand = await isCommandAvailable(sandbox, 'test');
        if (hasTestCommand) {
            const isDir = await safeRunCommand(sandbox, `test -d "${resolved.path}" && echo "dir" || echo "not_dir"`);
            if (isDir.success && isDir.output.trim() === 'dir') {
                return resolved.path;
            }
        } else {
            // Fallback: try to read directory to verify it exists and is a directory
            try {
                const dirContents = await sandbox.readDir(resolved.path);
                if (dirContents) {
                    return resolved.path;
                }
            } catch {
                // Not a directory or doesn't exist, continue to fallback
            }
        }
    }

    // Fallback to original path
    return inputPath.startsWith('/') ? inputPath : `./${inputPath}`;
}

// Safe command execution with fallback handling
export async function safeRunCommand(sandbox: SandboxManager, command: string, fallbackValue?: string): Promise<{ success: boolean; output: string; isReliable: boolean }> {
    try {
        const result = await sandbox.session.runCommand(command);
        // Some commands return success: false even when they work - check output too
        const hasOutput = !!result.output && result.output.trim().length > 0;
        const isActuallySuccessful = result.success ?? (hasOutput && !result.output.includes('command not found') && !result.output.includes('not found'));

        return {
            success: isActuallySuccessful,
            output: result.output || '',
            isReliable: result.success // Track if the success flag is reliable
        };
    } catch (error) {
        if (fallbackValue !== undefined) {
            return { success: true, output: fallbackValue, isReliable: false };
        }
        return { success: false, output: '', isReliable: false };
    }
}

// Check if a command is available
export async function isCommandAvailable(sandbox: SandboxManager, command: string): Promise<boolean> {
    const result = await safeRunCommand(sandbox, `which ${command} 2>/dev/null || command -v ${command} 2>/dev/null`);
    return result.success && result.output.trim().length > 0;
}

// Utility functions for path resolution and fuzzy matching
export async function resolvePath(inputPath: string, sandbox: SandboxManager): Promise<{ path: string | null; wasFuzzy: boolean }> {
    // Check if test command is available
    const hasTestCommand = await isCommandAvailable(sandbox, 'test');
    const hasRealpathCommand = await isCommandAvailable(sandbox, 'realpath');

    // If already absolute path, try it first
    if (inputPath.startsWith('/')) {
        if (hasTestCommand) {
            const result = await safeRunCommand(sandbox, `test -e "${inputPath}" && echo "exists" || echo "not_found"`);
            if (result.success && result.output.trim() === 'exists') {
                return { path: inputPath, wasFuzzy: false };
            }
        } else {
            // Fallback: try to read the file directly to check existence
            try {
                const file = await sandbox.readFile(inputPath);
                return { path: inputPath, wasFuzzy: false };
            } catch {
                // Continue to fuzzy matching
            }
        }
    } else {
        // Try relative to current directory first
        if (hasTestCommand && hasRealpathCommand) {
            const result = await safeRunCommand(sandbox, `test -e "${inputPath}" && realpath "${inputPath}" || echo "not_found"`);
            if (result.success && result.output.trim() !== 'not_found') {
```

## Overview

File located at `packages/ai/src/tools/shared/helpers/files.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
