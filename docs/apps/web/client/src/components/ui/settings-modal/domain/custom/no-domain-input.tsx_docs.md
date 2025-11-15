# no-domain-input.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/components/ui/settings-modal/domain/custom/no-domain-input.tsx`
- **Extension**: .tsx
- **Size**: 4,932 characters, 314 words, 130 lines
- **Language**: typescript

## Original Source

```typescript
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { Input } from '@onlook/ui/input';
import { useState } from 'react';
import { useDomainVerification, VerificationState } from './use-domain-verification';

export const NoDomainInput = () => {
    const [isLoading, setIsLoading] = useState(false);
    const { domainInput, setDomainInput, customDomain, verification, verificationState, ownedDomains, createVerificationRequest, removeVerificationRequest } = useDomainVerification();

    function getInputButtonText() {
        switch (verificationState) {
            case VerificationState.INPUTTING_DOMAIN:
                return 'Setup';
            case VerificationState.VERIFYING:
                return 'Loading...';
            default:
                return 'Edit';
        }
    }

    const handleEnter = async () => {
        setIsLoading(true);
        await createVerificationRequest();
        setIsLoading(false);
    };

    const handleButtonClick = async () => {
        setIsLoading(true);
        if (verificationState === VerificationState.INPUTTING_DOMAIN) {
            await createVerificationRequest();
        } else {
            await removeVerificationRequest();
        }
        setIsLoading(false);
    };

    return (
        <div className="space-y-2">
            <div className="flex justify-between items-start gap-2">
                <div className="w-1/3">
                    <p className="text-regularPlus text-muted-foreground">Custom URL</p>
                    <p className="text-small text-muted-foreground">
                        {`Input your domain  ${verificationState === VerificationState.INPUTTING_DOMAIN && ownedDomains.length > 0
                            ? 'or use previous'
                            : ''
                            }`}
                    </p>
                </div>
                <div className="flex flex-col gap-4 flex-1">
                    <div className="flex gap-2">
                        <Input
                            disabled={verificationState !== VerificationState.INPUTTING_DOMAIN}
                            value={domainInput}
                            onChange={(e) => setDomainInput(e.target.value)}
                            placeholder="example.com"
                            className="bg-background placeholder:text-muted-foreground"
                            onKeyDown={async (e) => {
                                if (e.key === 'Enter') {
                                    handleEnter();
                                }
                            }}
                        />
                        <Button
                            onClick={handleButtonClick}
                            variant="secondary"
                            size="sm"
                            className="h-9 text-smallPlus"
                            disabled={isLoading}
                        >
                            {isLoading && (
                                <Icons.LoadingSpinner className="h-4 w-4 animate-spin mr-2" />
                            )}
                            {getInputButtonText()}
                        </Button>
                    </div>
                    <ExistingDomains />
                </div>
            </div>
        </div>
    );
};

export const ExistingDomains = () => {
    const [isLoading, setIsLoading] = useState(false);
    const { ownedDomains, verificationState, reuseDomain } = useDomainVerification();

    if (ownedDomains.length === 0 || verificationState !== VerificationState.INPUTTING_DOMAIN) {
        return null;
    }

    const addExistingDomain = async (url: string) => {
        setIsLoading(true);
        await reuseDomain(url);
        setIsLoading(false);
    };

    return (
        <div className="flex flex-col gap-2 flex-1">
            {ownedDomains.length > 0 && (
                <p className="text-small text-muted-foreground">
                    You previously used these domains:
                </p>
            )}
            {ownedDomains.map((domain) => (
                <div
                    key={domain}
                    className="flex items-center text-small text-muted-foreground"
                >
                    <p>{domain}</p>
                    <Button
                        variant="outline"
                        size="sm"
                        className="ml-auto"
                        onClick={() => {
                            addExistingDomain(domain);
                        }}
                        disabled={isLoading}
                    >
                        {isLoading && (
                            <Icons.LoadingSpinner className="h-4 w-4 animate-spin mr-2" />
                        )}
                        Reuse Domain
                    </Button>
                </div>
            ))}
        </div>
    );
};

```

## High-Level Overview

This file is located at `apps/web/client/src/components/ui/settings-modal/domain/custom/no-domain-input.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `NoDomainInput`
- `getInputButtonText`
- `handleEnter`
- `handleButtonClick`
- `ExistingDomains`
- `addExistingDomain`

### Dependencies/Imports

- `@onlook/ui/button`
- `@onlook/ui/icons`
- `@onlook/ui/input`
- `react`
- `./use-domain-verification`

## Usage Examples

See the source code above for implementation details.

## Performance & Security Notes

- Review this file for any security-sensitive operations
- Check for proper input validation and error handling
- Ensure no hardcoded credentials or secrets

## Related Files

This file may interact with other files in the repository. See folder documentation for context.

## Tests

Check for corresponding test files in test directories.

---
*Documentation generated by Repo Book Generator v1.0.0*
