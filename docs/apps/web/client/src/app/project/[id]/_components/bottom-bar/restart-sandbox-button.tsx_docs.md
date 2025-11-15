# Documentation: restart-sandbox-button.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/bottom-bar/restart-sandbox-button.tsx`
- **Type**: TypeScript
- **Size**: 6271 bytes
- **Lines**: 163

## Source Preview

```tsx
'use client';

import { useEditorEngine } from '@/components/store/editor';
import { Icons } from '@onlook/ui/icons';
import { toast } from '@onlook/ui/sonner';
import { Tooltip, TooltipContent, TooltipTrigger } from '@onlook/ui/tooltip';
import { cn } from '@onlook/ui/utils';
import { observer } from 'mobx-react-lite';
import { useCallback, useEffect, useRef, useState } from 'react';

export const RestartSandboxButton = observer(({
    className,
}: {
    className?: string;
}) => {
    const editorEngine = useEditorEngine();
    const branches = editorEngine.branches;
    const [restarting, setRestarting] = useState(false);
    const timeoutIdRef = useRef<NodeJS.Timeout | null>(null);
    const [hasSandboxError, setHasSandboxError] = useState(false);
    const mountTimeRef = useRef<number>(Date.now());
    const checkInterval = 10000;

    // Extract error checking logic with proper dependencies
    const checkForError = useCallback(() => {
        const activeBranch = branches.activeBranch;
        if (!activeBranch) {
            setHasSandboxError(false);
            return false; // Stop checking
        }

        const branchData = branches.getBranchDataById(activeBranch.id);
        const sandbox = branchData?.sandbox;

        if (!sandbox?.session) {
            setHasSandboxError(false);
            return false; // Stop checking if no session
        }

        if (sandbox.session.provider) {
            setHasSandboxError(false);
        } else {
            // Only show error after initial grace period
            const timeSinceMount = Date.now() - mountTimeRef.current;
            if (timeSinceMount >= 5000) {
                setHasSandboxError(true);
            }
        }

        return true; // Continue checking
    }, [branches]);

    // TODO: iFrame should also detect 502 errors and set hasSandboxError to true
    useEffect(() => {
        // Clear any existing timer first
        if (timeoutIdRef.current) {
            clearTimeout(timeoutIdRef.current);
            timeoutIdRef.current = null;
        }

        const scheduleNextCheck = () => {
            const shouldContinue = checkForError();
            if (shouldContinue) {
                timeoutIdRef.current = setTimeout(scheduleNextCheck, checkInterval);
            }
        };

        // Initial delay for grace period if needed
        const timeSinceMount = Date.now() - mountTimeRef.current;
        const initialDelay = timeSinceMount < 5000 ? 5000 - timeSinceMount : 0;

        timeoutIdRef.current = setTimeout(scheduleNextCheck, initialDelay);

        return () => {
            if (timeoutIdRef.current) {
                clearTimeout(timeoutIdRef.current);
                timeoutIdRef.current = null;
            }
        };
    }, [checkForError, checkInterval]); // Re-run when checker or interval changes

    const handleRestartSandbox = async () => {
        try {
            if (restarting) {
                return;
            }
            const activeBranch = branches.activeBranch;
            if (!activeBranch) return;
            if (restarting) {
                return;
            }

            setRestarting(true);
            setHasSandboxError(false);
            // Reset mount time for grace period after restart
            mountTimeRef.current = Date.now();
            const sandbox = branches.getSandboxById(activeBranch.id);
            if (!sandbox?.session) {
                toast.error('Sandbox session not available');
                setRestarting(false);
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/bottom-bar/restart-sandbox-button.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
