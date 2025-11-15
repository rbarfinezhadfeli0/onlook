# Documentation: git.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/git/git.ts`
- **Type**: TypeScript
- **Size**: 14730 bytes
- **Lines**: 425

## Source Preview

```ts
import { makeAutoObservable } from 'mobx';
import stripAnsi from 'strip-ansi';

import { SUPPORT_EMAIL } from '@onlook/constants';
import { type GitCommit } from '@onlook/git';

import type { SandboxManager } from '../sandbox';
import { prepareCommitMessage, sanitizeCommitMessage, withSyncPaused } from '@/utils/git';

export const ONLOOK_DISPLAY_NAME_NOTE_REF = 'refs/notes/onlook-display-name';

export interface GitStatus {
    files: string[];
}

export interface GitCommandResult {
    success: boolean;
    output: string;
    error: string | null;
}

export class GitManager {
    commits: GitCommit[] | null = null;
    isLoadingCommits = false;

    constructor(private sandbox: SandboxManager) {
        makeAutoObservable(this);
    }

    /**
     * Initialize git manager - auto-initializes repo if needed and preloads commits
     */
    async init(): Promise<void> {
        const isInitialized = await this.isRepoInitialized();
        if (!isInitialized) {
            await this.initRepo();
        }
        await this.listCommits();
    }

    /**
     * Check if git repository is initialized
     */
    async isRepoInitialized(): Promise<boolean> {
        try {
            return (await this.sandbox.fileExists('.git')) || false;
        } catch (error) {
            console.error('Error checking if repository is initialized:', error);
            return false;
        }
    }

    /**
     * Ensure git config is set with default values if not already configured
     */
    async ensureGitConfig(): Promise<boolean> {
        try {
            if (!this.sandbox.session) {
                console.error('No sandbox session available');
                return false;
            }

            // Check if user.name is set
            const nameResult = await this.runCommand('git config user.name');
            const emailResult = await this.runCommand('git config user.email');

            const hasName = nameResult.success && nameResult.output.trim();
            const hasEmail = emailResult.success && emailResult.output.trim();

            // If both are already set, no need to configure
            if (hasName && hasEmail) {
                return true;
            }

            // Set user.name if not configured
            if (!hasName) {
                const nameConfigResult = await this.runCommand('git config user.name "Onlook"');
                if (!nameConfigResult.success) {
                    console.error('Failed to set git user.name:', nameConfigResult.error);
                }
            }

            // Set user.email if not configured
            if (!hasEmail) {
                const emailConfigResult = await this.runCommand(
                    `git config user.email "${SUPPORT_EMAIL}"`,
                );
                if (!emailConfigResult.success) {
                    console.error('Failed to set git user.email:', emailConfigResult.error);
                }
            }

            return true;
        } catch (error) {
            console.error('Failed to ensure git config:', error);
            return false;
        }
    }

    /**
```

## Overview

File located at `apps/web/client/src/components/store/editor/git/git.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
