# Documentation: page.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/callback/github/install/page.tsx`
- **Type**: TypeScript
- **Size**: 9373 bytes
- **Lines**: 208

## Source Preview

```tsx
'use client';

import { api } from '@/trpc/react';
import { Routes } from '@/utils/constants';
import { Button } from '@onlook/ui/button';
import { Card, CardContent, CardDescription, CardTitle } from '@onlook/ui/card';
import { Icons } from '@onlook/ui/icons';
import { AnimatePresence, motion } from 'motion/react';
import { useRouter, useSearchParams } from 'next/navigation';
import { useEffect, useState } from 'react';

type CallbackState = 'loading' | 'success' | 'error';

export default function GitHubInstallCallbackPage() {
    const router = useRouter();
    const searchParams = useSearchParams();
    const [state, setState] = useState<CallbackState>('loading');
    const [message, setMessage] = useState<string>('');

    const handleInstallationCallback = api.github.handleInstallationCallbackUrl.useMutation();

    useEffect(() => {
        const installationId = searchParams.get('installation_id');
        const setupAction = searchParams.get('setup_action');
        const stateParam = searchParams.get('state');

        console.log('GitHub installation callback:', { installationId, setupAction, state: stateParam });

        if (!installationId) {
            setState('error');
            setMessage('Missing installation_id parameter');
            return;
        }

        if (!setupAction) {
            setState('error');
            setMessage('Missing setup_action parameter');
            return;
        }

        if (!stateParam) {
            setState('error');
            setMessage('Missing state parameter');
            return;
        }

        // Call the TRPC mutation to handle the callback
        handleInstallationCallback.mutate(
            {
                installationId,
                setupAction: setupAction,
                state: stateParam,
            },
            {
                onSuccess: (data) => {
                    setState('success');
                    setMessage(data.message);
                    console.log('GitHub App installation completed:', data);

                    setTimeout(() => {
                        // Close the tab since we are using a new tab
                        window.close();
                    }, 3000);
                },
                onError: (error) => {
                    setState('error');
                    setMessage(error.message);
                    console.error('GitHub App installation callback failed:', error);
                },
            }
        );
    }, []);

    const StateContainer = ({
        indicatorColor,
        indicatorIcon: IndicatorIcon,
        indicatorAnimated = false,
        iconAnimated = false,
        title,
        description,
        isError = false,
        actions
    }: {
        indicatorColor: string;
        indicatorIcon: React.ComponentType<{ className?: string }>;
        indicatorAnimated?: boolean;
        iconAnimated?: boolean;
        title: string;
        description: string;
        isError?: boolean;
        actions?: React.ReactNode;
    }) => (
        <div className="flex flex-col items-center gap-2 w-full">
            {iconAnimated ? (
                <motion.div
                    initial={{ scale: 0.8, opacity: 0 }}
                    animate={{ scale: 1, opacity: 1 }}
                    transition={{ duration: 0.3, ease: "easeOut" }}
                >
                    <div className={`relative w-16 h-16 rounded-full ${indicatorColor} flex items-center justify-center mb-2`}>
```

## Overview

File located at `apps/web/client/src/app/callback/github/install/page.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
