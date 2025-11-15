# Documentation: fork.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/project/fork.ts`
- **Type**: TypeScript
- **Size**: 9710 bytes
- **Lines**: 295

## Source Preview

```ts
import { protectedProcedure } from '@/server/api/trpc';
import { trackEvent } from '@/utils/analytics/server';
import { CodeProvider, getStaticCodeProvider } from '@onlook/code-provider';
import { getSandboxPreviewUrl, Tags } from '@onlook/constants';
import {
    branches,
    canvases,
    createDefaultCanvas,
    createDefaultFrame,
    createDefaultUserCanvas,
    DefaultFrameType,
    frames,
    projects,
    userCanvases,
    userProjects,
    type Branch,
    type Canvas,
    type Frame as DbFrame,
    type Project
} from '@onlook/db';
import { ProjectRole } from '@onlook/models';
import { eq } from 'drizzle-orm';
import { v4 as uuidv4 } from 'uuid';
import { z } from 'zod';

type ForkedBranch = {
    newBranch: Branch;
    newSandboxUrl: string;
};

type SourceProjectWithRelations = Project & {
    canvas?: {
        frames: (DbFrame & { branch?: Branch | null })[];
        userCanvases: any[];
    } | null;
    branches: Branch[];
};

/**
 * Validates that the source project exists and has branches
 */
function validateSourceProject(sourceProject: SourceProjectWithRelations | undefined): asserts sourceProject is SourceProjectWithRelations {
    if (!sourceProject) {
        throw new Error('Source project not found');
    }

    if (!sourceProject.branches || sourceProject.branches.length === 0) {
        throw new Error('Source project has no branches');
    }
}

/**
 * Forks all branches and creates sandbox projects for each
 */
async function forkAllBranches(
    sourceBranches: Branch[],
    sourceProjectName: string
): Promise<Map<string, ForkedBranch>> {
    const CodesandboxProvider = await getStaticCodeProvider(CodeProvider.CodeSandbox);
    const branchMapping = new Map<string, ForkedBranch>();

    for (const sourceBranch of sourceBranches) {
        if (!sourceBranch.sandboxId) {
            throw new Error(`Branch ${sourceBranch.name} has no sandbox ID`);
        }

        const newSandbox = await CodesandboxProvider.createProject({
            source: 'template',
            id: sourceBranch.sandboxId,
            title: `${sourceProjectName} (Fork) - ${sourceBranch.name}`,
            tags: ['template-fork'],
        });

        const newSandboxUrl = getSandboxPreviewUrl(newSandbox.id, 3000);
        const newBranch: Branch = {
            ...sourceBranch,
            id: uuidv4(),
            sandboxId: newSandbox.id,
            createdAt: new Date(),
            updatedAt: new Date(),
        };

        branchMapping.set(sourceBranch.id, {
            newBranch,
            newSandboxUrl,
        });
    }

    return branchMapping;
}

/**
 * Creates new project data from source project
 */
function createNewProjectData(sourceProject: SourceProjectWithRelations, customName?: string) {
    return {
        name: customName || `${sourceProject.name} (Copy)`,
        description: sourceProject.description,
        tags: sourceProject.tags?.filter(tag => tag !== Tags.TEMPLATE) ?? [],
        previewImgUrl: sourceProject.previewImgUrl,
```

## Overview

File located at `apps/web/client/src/server/api/routers/project/fork.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
