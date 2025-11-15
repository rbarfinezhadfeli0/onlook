# Documentation: user-delete-section.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/ui/settings-modal/user-delete-section.tsx`
- **Type**: TypeScript
- **Size**: 9374 bytes
- **Lines**: 193

## Source Preview

```tsx
'use client';

import { api } from '@/trpc/react';
import { Routes } from '@/utils/constants';
import { createClient } from '@/utils/supabase/client';
import { Button } from '@onlook/ui/button';
import { Dialog, DialogContent, DialogDescription, DialogFooter, DialogHeader, DialogTitle } from '@onlook/ui/dialog';
import { Input } from '@onlook/ui/input';
import { Label } from '@onlook/ui/label';
import { toast } from '@onlook/ui/sonner';
import { observer } from 'mobx-react-lite';
import { useRouter } from 'next/navigation';
import { useState } from 'react';

export const UserDeleteSection = observer(() => {
    const router = useRouter();
    const { data: user } = api.user.get.useQuery();
    const [showDeleteModal, setShowDeleteModal] = useState(false);
    const [deleteEmail, setDeleteEmail] = useState('');
    const [deleteConfirmText, setDeleteConfirmText] = useState('');
    const [showFinalDeleteConfirm, setShowFinalDeleteConfirm] = useState(false);
    const { mutateAsync: deleteUser } = api.user.delete.useMutation();

    const handleDeleteAccount = () => {
        setShowDeleteModal(true);
    };

    const handleDeleteConfirm = () => {
        setShowDeleteModal(false);
        setShowFinalDeleteConfirm(true);
    };

    const handleFinalDeleteAccount = async () => {
        try {
            await deleteUser();
            await handleDeleteSuccess();
        } catch (error) {
            toast.error('Failed to delete account');
            console.error('Failed to delete account', error);
        }
    };

    const handleDeleteSuccess = async () => {
        toast.success('Account deleted successfully');

        // Reset form
        setShowFinalDeleteConfirm(false);
        setDeleteEmail('');
        setDeleteConfirmText('');

        // Sign out
        const supabase = createClient();
        await supabase.auth.signOut();
        router.push(Routes.LOGIN);
    };

    const canProceedWithDelete = deleteEmail === user?.email && deleteConfirmText === 'DELETE';

    return (
        <>
            {/* Delete Account Section */}
            <div className="flex items-center justify-between py-4">
                <div className="space-y-1">
                    <p className="text-regularPlus font-medium">Delete Account</p>
                    <p className="text-small text-muted-foreground">
                        Permanently delete your account and all associated data
                    </p>
                </div>
                <Button
                    variant="outline"
                    size="sm"
                    onClick={handleDeleteAccount}
                    className="text-red-200 hover:text-red-100 border-red-200 hover:border-red-100 hover:bg-red-500/10"
                >
                    Delete
                </Button>
            </div>

            {/* Delete Account Confirmation Modal */}
            <Dialog open={showDeleteModal} onOpenChange={setShowDeleteModal}>
                <DialogContent className="max-w-lg">
                    <DialogHeader>
                        <DialogTitle>Delete account - are you sure?</DialogTitle>
                        <DialogDescription asChild className="pt-2">
                            <div className="space-y-2">
                                <p>Deleting your account will:</p>
                                <div className="space-y-1 text-sm">
                                    <div className="flex items-start gap-2">
                                        <span className="mt-0.5">•</span>
                                        <span>Permanently delete your account and prevent you from creating new projects.</span>
                                    </div>
                                    <div className="flex items-start gap-2">
                                        <span className="mt-0.5">•</span>
                                        <span>Delete all of your projects from Onlook's servers.</span>
                                    </div>
                                    <div className="flex items-start gap-2">
                                        <span className="mt-0.5">•</span>
                                        <span>You cannot create a new account using the same email address.</span>
                                    </div>
                                    <div className="flex items-start gap-2">
```

## Overview

File located at `apps/web/client/src/components/ui/settings-modal/user-delete-section.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
