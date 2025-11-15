# Documentation: main.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/invitation/[id]/_components/main.tsx`
- **Type**: TypeScript
- **Size**: 5981 bytes
- **Lines**: 143

## Source Preview

```tsx
'use client';

import { api } from '@/trpc/react';
import { Routes } from '@/utils/constants';
import { resetTelemetry } from '@/utils/telemetry';
import { createClient } from '@/utils/supabase/client';
import { getReturnUrlQueryParam } from '@/utils/url';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { Skeleton } from '@onlook/ui/skeleton';
import Link from 'next/link';
import { usePathname, useRouter, useSearchParams } from 'next/navigation';

export function Main({ invitationId }: { invitationId: string }) {
    const router = useRouter();
    const pathname = usePathname();
    const searchParams = useSearchParams();
    const token = useSearchParams().get('token');
    const { data: invitation, isLoading: loadingInvitation, error: getInvitationError } = api.invitation.getWithoutToken.useQuery({
        id: invitationId,
    });

    const { mutate: acceptInvitation, isPending: isAcceptingInvitation, error: acceptInvitationError } = api.invitation.accept.useMutation({
        onSuccess: () => {
            if (invitation?.projectId) {
                router.push(`${Routes.PROJECT}/${invitation.projectId}`);
            } else {
                router.push(Routes.PROJECTS);
            }
        },
    });

    const handleReAuthenticate = async () => {
        const supabase = createClient();
        // Clear analytics/feedback identities before signing out
        void resetTelemetry();
        await supabase.auth.signOut();
        const currentUrl = `${pathname}${searchParams.toString() ? `?${searchParams.toString()}` : ''}`;
        router.push(`${Routes.LOGIN}?${getReturnUrlQueryParam(currentUrl)}`);
    }

    const error = getInvitationError || acceptInvitationError;

    if (loadingInvitation) {
        return (
            <div className="flex justify-center w-full h-full">
                <div className="flex flex-col items-center justify-center w-5/6 md:w-1/2 gap-4">
                    <Skeleton className="w-full h-10" />
                    <Skeleton className="w-full h-40" />
                    <div className="flex justify-center">
                        <Skeleton className="w-full h-10 w-20" />
                    </div>
                </div>
            </div>
        );
    }

    if (error) {
        return (
            <div className="flex flex-row w-full">
                <div className="w-full h-full flex flex-col items-center justify-center gap-4">
                    <div className="flex items-center gap-4">
                        <Icons.ExclamationTriangle className="h-6 w-6" />
                        <div className="text-2xl">Error accepting invitation</div>
                    </div>
                    <div className="text-md">
                        {error.message}
                    </div>
                    <div className="flex justify-center gap-4">
                        <Button
                            type="button"
                            variant="outline"
                            onClick={() => {
                                router.push(Routes.PROJECTS);
                            }}
                        >
                            <Icons.ArrowLeft className="h-4 w-4" />
                            Back to home
                        </Button>
                        <Button
                            type="button"
                            onClick={handleReAuthenticate}
                        >
                            Log in with different account
                        </Button>
                    </div>
                </div>
            </div>
        );
    }

    if (!invitation || !token) {
        return (
            <div className="flex flex-row w-full">
                <div className="w-full h-full flex flex-col items-center justify-center gap-4">
                    <div className="flex items-center gap-4">
                        <Icons.ExclamationTriangle className="h-6 w-6" />
                        <div className="text-xl">Invitation not found</div>
                    </div>
                    <div className="text-md">
```

## Overview

File located at `apps/web/client/src/app/invitation/[id]/_components/main.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
