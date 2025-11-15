# Documentation: provider.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/store/hosting/provider.tsx`
- **Type**: TypeScript
- **Size**: 8577 bytes
- **Lines**: 254

## Source Preview

```tsx
'use client';

import { useEditorEngine } from '@/components/store/editor';
import { api } from '@/trpc/react';
import { type Deployment } from '@onlook/db';
import { DeploymentStatus, DeploymentType } from '@onlook/models';
import { toast } from '@onlook/ui/sonner';
import { createContext, useContext, useEffect, useMemo, useState, type ReactNode } from 'react';

interface PublishParams {
    projectId: string;
    type: DeploymentType;
    sandboxId: string;
    buildScript?: string;
    buildFlags?: string;
    envVars?: Record<string, string>;
}

interface HostingContextValue {
    // State for each deployment type
    deployments: Record<DeploymentType, Deployment | null>;
    isDeploying: (type: DeploymentType) => boolean;

    // Operations
    publish: (params: PublishParams) => Promise<{ success: boolean } | null>;
    unpublish: (projectId: string, type: DeploymentType) => Promise<{ deploymentId: string } | null>;
    cancel: (type: DeploymentType) => Promise<void>;

    // Utilities
    refetch: (type: DeploymentType) => void;
    refetchAll: () => void;
}

const HostingContext = createContext<HostingContextValue | null>(null);

interface HostingProviderProps {
    children: ReactNode;
}

export const HostingProvider = ({ children }: HostingProviderProps) => {
    const editorEngine = useEditorEngine();
    const [subscriptionStates, setSubscriptionStates] = useState<Record<DeploymentType, boolean>>({
        [DeploymentType.PREVIEW]: false,
        [DeploymentType.CUSTOM]: false,
        [DeploymentType.UNPUBLISH_PREVIEW]: false,
        [DeploymentType.UNPUBLISH_CUSTOM]: false,
    });

    // API hooks for all deployment types
    const previewQuery = api.publish.deployment.getByType.useQuery({
        projectId: editorEngine.projectId,
        type: DeploymentType.PREVIEW,
    }, {
        refetchInterval: subscriptionStates[DeploymentType.PREVIEW] ? 1000 : false,
    });

    const customQuery = api.publish.deployment.getByType.useQuery({
        projectId: editorEngine.projectId,
        type: DeploymentType.CUSTOM,
    }, {
        refetchInterval: subscriptionStates[DeploymentType.CUSTOM] ? 1000 : false,
    });

    const unpublishPreviewQuery = api.publish.deployment.getByType.useQuery({
        projectId: editorEngine.projectId,
        type: DeploymentType.UNPUBLISH_PREVIEW,
    }, {
        refetchInterval: subscriptionStates[DeploymentType.UNPUBLISH_PREVIEW] ? 1000 : false,
    });

    const unpublishCustomQuery = api.publish.deployment.getByType.useQuery({
        projectId: editorEngine.projectId,
        type: DeploymentType.UNPUBLISH_CUSTOM,
    }, {
        refetchInterval: subscriptionStates[DeploymentType.UNPUBLISH_CUSTOM] ? 1000 : false,
    });

    // Mutations
    const { mutateAsync: runCreateDeployment } = api.publish.deployment.create.useMutation();
    const { mutateAsync: runUpdateDeployment } = api.publish.deployment.update.useMutation();
    const { mutateAsync: runDeployment } = api.publish.deployment.run.useMutation();
    const { mutateAsync: runUnpublish } = api.publish.unpublish.useMutation();
    const { mutateAsync: runCancel } = api.publish.deployment.cancel.useMutation();

    // Organize deployments by type
    const deployments = useMemo(() => ({
        [DeploymentType.PREVIEW]: previewQuery.data,
        [DeploymentType.CUSTOM]: customQuery.data,
        [DeploymentType.UNPUBLISH_PREVIEW]: unpublishPreviewQuery.data,
        [DeploymentType.UNPUBLISH_CUSTOM]: unpublishCustomQuery.data,
    }), [previewQuery.data, customQuery.data, unpublishPreviewQuery.data, unpublishCustomQuery.data]);

    // Check if any deployment is in progress
    const isDeploying = (type: DeploymentType): boolean => {
        return deployments[type]?.status === DeploymentStatus.IN_PROGRESS ||
            deployments[type]?.status === DeploymentStatus.PENDING;
    };

    // Stop polling when deployments complete, start polling when in progress
    useEffect(() => {
```

## Overview

File located at `apps/web/client/src/components/store/hosting/provider.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
