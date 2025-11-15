# Documentation: manager.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/publish/manager.ts`
- **Type**: TypeScript
- **Size**: 15409 bytes
- **Lines**: 449

## Source Preview

```ts
import type { Provider } from '@onlook/code-provider';
import {
    CUSTOM_OUTPUT_DIR,
    DefaultSettings,
    EXCLUDED_PUBLISH_DIRECTORIES,
    ONLOOK_PRELOAD_SCRIPT_FILE,
    SUPPORTED_LOCK_FILES
} from '@onlook/constants';
import type { Deployment, deploymentUpdateSchema } from '@onlook/db';
import { addBuiltWithScript, injectBuiltWithScript } from '@onlook/growth';
import { DeploymentStatus } from '@onlook/models';
import { addNextBuildConfig } from '@onlook/parser';
import {
    convertToBase64,
    isBinaryFile,
    isEmptyString,
    isNullOrUndefined,
    LogTimer,
    updateGitignore,
    type FileOperations,
} from '@onlook/utility';
import { type FreestyleFile } from 'freestyle-sandboxes';
import type { z } from 'zod';

export class PublishManager {
    constructor(private readonly provider: Provider) { }

    private get fileOps(): FileOperations {
        return {
            readFile: async (path: string) => {
                const { file } = await this.provider.readFile({
                    args: {
                        path,
                    },
                });
                return file.toString();
            },
            writeFile: async (path: string, content: string) => {
                const res = await this.provider.writeFile({
                    args: {
                        path,
                        content,
                        overwrite: true,
                    },
                });
                return res.success;
            },
            fileExists: async (path: string) => {
                try {
                    const stat = await this.provider.statFile({
                        args: {
                            path,
                        },
                    });
                    return stat.type === 'file';
                } catch (error) {
                    console.error(`[fileExists] Error checking if file exists at ${path}:`, error);
                    return false;
                }
            },
            copy: async (
                source: string,
                destination: string,
                recursive?: boolean,
                overwrite?: boolean,
            ) => {
                await this.provider.copyFiles({
                    args: {
                        sourcePath: source,
                        targetPath: destination,
                        recursive,
                        overwrite,
                    },
                });
                return true;
            },
            delete: async (path: string, recursive?: boolean) => {
                await this.provider.deleteFiles({
                    args: {
                        path,
                        recursive,
                    },
                });
                return true;
            },
        };
    }

    async publish({
        deploymentId,
        buildScript,
        buildFlags,
        skipBadge,
        envVars,
        updateDeployment,
    }: {
        deploymentId: string;
        buildScript: string;
        buildFlags: string;
        skipBadge: boolean;
```

## Overview

File located at `apps/web/client/src/server/api/routers/publish/manager.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
