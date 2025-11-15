# Documentation: db.ts

## File Metadata
- **Path**: `packages/db/src/seed/db.ts`
- **Type**: TypeScript
- **Size**: 9431 bytes
- **Lines**: 356

## Source Preview

```ts
import { createDefaultProject } from '@/defaults/project';
import { Tags } from '@onlook/constants';
import {
    branches,
    canvases,
    conversations,
    createDefaultCanvas, createDefaultFrame, createDefaultUserCanvas,
    deployments,
    frames,
    legacySubscriptions,
    messages,
    previewDomains,
    prices,
    products,
    projectCustomDomains,
    projects,
    rateLimits,
    subscriptions,
    usageRecords,
    userCanvases,
    userProjects,
    users,
    type Branch,
    type Conversation,
    type Message,
    type Price,
    type Product,
    type RateLimit,
    type Subscription,
    type User
} from '@onlook/db';
import { db } from '@onlook/db/src/client';
import {
    MessageContextType,
    ProjectRole,
    type MessageContext,
} from '@onlook/models';
import { PriceKey, ProductType, SubscriptionStatus } from '@onlook/stripe';
import { v4 as uuidv4 } from 'uuid';
import { createDefaultBranch } from '../defaults/branch';
import { SEED_USER } from './constants';

const user0 = {
    id: SEED_USER.ID,
    email: SEED_USER.EMAIL,
    firstName: SEED_USER.FIRST_NAME,
    lastName: SEED_USER.LAST_NAME,
    displayName: SEED_USER.DISPLAY_NAME,
    avatarUrl: SEED_USER.AVATAR_URL,
    createdAt: new Date(),
    updatedAt: new Date(),
    stripeCustomerId: null,
    githubInstallationId: null,
} satisfies User;

const project0 = createDefaultProject({
    overrides: {
        name: 'Preload Script Test',
    },
});

const project1 = createDefaultProject({
    overrides: {
        name: 'Mock Template (This doesn\'t work)',
        tags: [Tags.TEMPLATE],
    },
});

const branch0 = createDefaultBranch({
    projectId: project0.id,
    sandboxId: '123456',
});

const branch1 = {
    id: uuidv4(),
    projectId: project0.id,
    name: 'branch1',
    isDefault: false,
    createdAt: new Date(),
    updatedAt: new Date(),
    description: 'Secondary branch',
    gitBranch: null,
    gitCommitSha: null,
    gitRepoUrl: null,
    sandboxId: '123456',
} satisfies Branch;

const branch2 = {
    id: uuidv4(),
    projectId: project1.id,
    name: 'main',
    isDefault: true,
    createdAt: new Date(),
    updatedAt: new Date(),
    description: 'Main branch',
    gitBranch: null,
    gitCommitSha: null,
    gitRepoUrl: null,
    sandboxId: '123456',
} satisfies Branch;
```

## Overview

File located at `packages/db/src/seed/db.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
