# plans.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/components/ui/avatar-dropdown/plans.tsx`
- **Extension**: .tsx
- **Size**: 4,390 characters, 374 words, 91 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import { useStateManager } from '@/components/store/state';
import { api } from '@/trpc/react';
import { FREE_PRODUCT_CONFIG, ProductType, ScheduledSubscriptionAction } from '@onlook/stripe';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { Progress } from '@onlook/ui/progress';
import { debounce } from 'lodash';
import { observer } from 'mobx-react-lite';
import { useEffect } from 'react';

export const UsageSection = observer(({ open }: { open: boolean }) => {
    const state = useStateManager();
    const { data: subscription, isLoading: subscriptionLoading } = api.subscription.get.useQuery();
    const { data: usageData, refetch: refetchUsage, isLoading: usageLoading } = api.usage.get.useQuery();

    const debouncedRefetchUsage = debounce(refetchUsage, 1000, { leading: true, trailing: false });
    useEffect(() => {
        if (open) {
            debouncedRefetchUsage();
        }
    }, [open]);

    const isLoading = subscriptionLoading || usageLoading;

    const product = subscription?.product ?? FREE_PRODUCT_CONFIG;
    const price = product?.type === ProductType.FREE ? 'Trial' : 'Active';
    let usage = product?.type === ProductType.FREE ? usageData?.daily : usageData?.monthly;

    const usagePercent = usage && usage.limitCount > 0 ? usage.usageCount / usage.limitCount * 100 : 0;

    const handleGetMoreCredits = () => {
        state.isSubscriptionModalOpen = true;
    };

    const getSubscriptionChangeMessage = () => {
        let message = '';
        if (subscription?.scheduledChange?.scheduledAction === ScheduledSubscriptionAction.PRICE_CHANGE && subscription.scheduledChange.price) {
            message = `Your ${subscription.scheduledChange.price.monthlyMessageLimit} messages a month plan starts on ${subscription.scheduledChange.scheduledChangeAt.toLocaleDateString('en-US', { month: 'long', day: 'numeric', year: 'numeric' })}`;
        } else if (subscription?.scheduledChange?.scheduledAction === ScheduledSubscriptionAction.CANCELLATION) {
            message = `Your subscription will end on ${subscription.scheduledChange.scheduledChangeAt.toLocaleDateString('en-US', { month: 'long', day: 'numeric', year: 'numeric' })}`;
        }

        if (message) {
            return (
                <div className="text-amber text-mini text-balance">
                    {message}
                </div>
            );
        }
    }

    return (
        <div className="p-4 w-full text-sm flex flex-col gap-4">
            <div className="flex justify-between items-center">
                <div>
                    {isLoading ? (
                        <>
                            <div className="text-sm h-4 bg-muted rounded animate-pulse mb-1 w-24"></div>
                            <div className="text-muted-foreground h-4 bg-muted rounded animate-pulse w-16"></div>
                        </>
                    ) : (
                        <>
                            <div className="text-sm">{product.name}</div>
                            <div className="text-muted-foreground">{price}</div>
                        </>
                    )}
                </div>
                <div className="text-right">
                    {isLoading ? (
                        <>
                            <div className="text-sm h-4 bg-muted rounded animate-pulse mb-1 w-20"></div>
                            <div className="text-muted-foreground h-4 bg-muted rounded animate-pulse w-24"></div>
                        </>
                    ) : (
                        <>
                            <div>{usage?.usageCount ?? 0} <span className="text-muted-foreground">of</span> {usage?.limitCount ?? 0}</div>
                            <div className="text-muted-foreground">{usage?.period === 'day' ? 'daily' : 'monthly'} chats used</div>
                        </>
                    )}
                </div>
            </div>
            {!isLoading && getSubscriptionChangeMessage()}
            <Progress value={isLoading ? 0 : usagePercent} className="w-full" />
            <Button className="w-full flex items-center justify-center gap-2 bg-blue-400 text-white hover:bg-blue-500" onClick={handleGetMoreCredits}>
                <Icons.Sparkles className="mr-1 h-4 w-4" /> Get more Credits
            </Button>
        </div>
    );
});
```

## High-Level Overview

This file is located at `apps/web/client/src/components/ui/avatar-dropdown/plans.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `handleGetMoreCredits`
- `getSubscriptionChangeMessage`

### Dependencies/Imports

- `@/components/store/state`
- `@/trpc/react`
- `@onlook/stripe`
- `@onlook/ui/button`
- `@onlook/ui/icons`
- `@onlook/ui/progress`
- `lodash`
- `mobx-react-lite`
- `react`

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
