# Documentation: use-domain-verification.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/ui/settings-modal/domain/custom/use-domain-verification.tsx`
- **Type**: TypeScript
- **Size**: 7585 bytes
- **Lines**: 196

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { api } from '@/trpc/react';
import type { CustomDomainVerification } from '@onlook/db/src/schema/domain/custom/verification';
import { VerificationRequestStatus, type DomainInfo } from '@onlook/models';
import { createContext, useContext, useEffect, useState, type ReactNode } from 'react';
import { toast } from 'sonner';

export enum VerificationState {
    INPUTTING_DOMAIN = 'inputting_domain',
    CREATING_VERIFICATION = 'creating_verification',
    VERIFICATION_CREATED = 'verification_created',

    VERIFYING = 'verifying',
    VERIFIED = 'verified',
}

interface DomainVerificationContextType {
    domainInput: string;
    setDomainInput: (input: string) => void;
    customDomain: DomainInfo | null;
    verification: CustomDomainVerification | null;
    verificationState: VerificationState;
    error: string | null;
    ownedDomains: string[];
    reuseDomain: (domain: string) => Promise<void>;
    createVerificationRequest: () => Promise<void>;
    removeVerificationRequest: () => Promise<void>;
    verifyVerificationRequest: () => Promise<void>;
    removeVerifiedDomain: (domain: string) => Promise<void>;
}

const DomainVerificationContext = createContext<DomainVerificationContextType | undefined>(undefined);

export const DomainVerificationProvider = ({ children }: { children: ReactNode }) => {
    const editorEngine = useEditorEngine();

    const [verificationState, setVerificationState] = useState(VerificationState.INPUTTING_DOMAIN);
    const [error, setError] = useState<string | null>(null);

    const { data: customDomain, refetch: refetchCustomDomain } = api.domain.custom.get.useQuery({ projectId: editorEngine.projectId });
    const { data: verification, refetch: refetchVerification } = api.domain.verification.getActive.useQuery({ projectId: editorEngine.projectId });
    const { mutateAsync: createDomainVerification } = api.domain.verification.create.useMutation();
    const { mutateAsync: removeDomainVerification } = api.domain.verification.remove.useMutation();
    const { mutateAsync: verifyDomain } = api.domain.verification.verify.useMutation();
    const { data: ownedDomains = [] } = api.domain.custom.getOwnedDomains.useQuery();
    const { mutateAsync: verifyOwnedDomain } = api.domain.verification.verifyOwnedDomain.useMutation();
    const { mutateAsync: removeProjectCustomDomain } = api.domain.custom.remove.useMutation();
    const [domainInput, setDomainInput] = useState(verification?.fullDomain ?? '');

    useEffect(() => {
        if (verification === undefined) {
            return;
        }
        if (verification === null) {
            setVerificationState(VerificationState.INPUTTING_DOMAIN);
            return;
        }
        if (verification.status === VerificationRequestStatus.PENDING) {
            setVerificationState(VerificationState.VERIFICATION_CREATED);
        } else if (verification.status === VerificationRequestStatus.VERIFIED) {
            setVerificationState(VerificationState.VERIFIED);
        }
    }, [verification]);

    const createVerificationRequest = async () => {
        try {
            setVerificationState(VerificationState.CREATING_VERIFICATION);
            setError(null);
            const verificationRequest = await createDomainVerification({
                domain: domainInput,
                projectId: editorEngine.projectId,
            });
            if (!verificationRequest) {
                setError('Failed to create domain verification');
                setVerificationState(VerificationState.INPUTTING_DOMAIN);
                return;
            }
            await refetchVerification();
            setError(null);
        } catch (error) {
            setError(error instanceof Error ? error.message : 'Failed to create domain verification');
        }
    };

    const removeVerificationRequest = async () => {
        try {
            if (!verification) {
                setError('No verification request to remove');
                return;
            }
            await removeDomainVerification({
                verificationId: verification.id,
            });
            await refetchVerification();
            setVerificationState(VerificationState.INPUTTING_DOMAIN);
            setError(null);
        } catch (error) {
            setError(error instanceof Error ? error.message : 'Failed to remove verification request');
        }
    };
```

## Overview

File located at `apps/web/client/src/components/ui/settings-modal/domain/custom/use-domain-verification.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
