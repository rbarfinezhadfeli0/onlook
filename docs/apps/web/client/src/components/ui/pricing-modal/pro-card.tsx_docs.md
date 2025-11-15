# Documentation: pro-card.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/ui/pricing-modal/pro-card.tsx`
- **Type**: TypeScript
- **Size**: 10287 bytes
- **Lines**: 252

## Source Preview

```tsx
import { transKeys } from '@/i18n/keys';
import { api } from '@/trpc/react';
import { PriceKey, PRO_PRODUCT_CONFIG } from '@onlook/stripe';
import { Badge } from "@onlook/ui/badge";
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { MotionCard } from '@onlook/ui/motion-card';
import { Select, SelectContent, SelectGroup, SelectItem, SelectTrigger, SelectValue } from '@onlook/ui/select';
import { toast } from '@onlook/ui/sonner';
import { motion } from 'motion/react';
import { useTranslations } from 'next-intl';
import { useEffect, useState } from 'react';
import { LegacyPromotion } from './legacy-promotion';
import { useSubscription } from './use-subscription';

export const formatPrice = (cents: number) => `$${Math.round(cents / 100)}/month`;

const PRO_FEATURES = [
    'Unlimited projects',
    'Deploy to a custom domain',
    'Collaborate with your team',
    'Turn projects into templates',
];

export const ProCard = ({
    delay,
    isUnauthenticated = false,
    onSignupClick,
}: {
    delay: number;
    isUnauthenticated?: boolean;
    onSignupClick?: () => void;
}) => {
    const t = useTranslations();
    const { subscription, isPro, refetchSubscription, setIsCheckingSubscription } = useSubscription();
    const { mutateAsync: checkout } = api.subscription.checkout.useMutation();
    const { mutateAsync: getPriceId } = api.subscription.getPriceId.useMutation();
    const { mutateAsync: updateSubscription } = api.subscription.update.useMutation();
    const { mutateAsync: releaseSubscriptionSchedule } = api.subscription.releaseSubscriptionSchedule.useMutation();

    const [isCheckingOut, setIsCheckingOut] = useState(false);
    const [selectedTier, setSelectedTier] = useState<PriceKey>(PriceKey.PRO_MONTHLY_TIER_1);

    const selectedTierData = PRO_PRODUCT_CONFIG.prices.find(tier => tier.key === selectedTier);
    const isNewTierSelected = selectedTier !== subscription?.price.key;
    const isPendingTierSelected = selectedTier !== subscription?.price.key && selectedTier === subscription?.scheduledChange?.price?.key;

    if (!PRO_PRODUCT_CONFIG.prices.length) {
        throw new Error('No pro tiers found');
    }

    const handleCheckout = async () => {
        try {
            if (isPro) {
                if (isPendingTierSelected) {
                    await handleCancelScheduledDowngrade();
                } else if (isNewTierSelected) {
                    await updateExistingSubscription();
                } else {
                    throw new Error('No action to perform');
                }
            } else {
                await createCheckoutSession();
            }
        } catch (error) {
            toast.error(t(transKeys.pricing.toasts.error.title), {
                description: error instanceof Error ? error.message : 'Unknown error',
            });
            console.error('Payment error:', error);
        } finally {
            setIsCheckingOut(false);
        }
    };

    const handleCancelScheduledDowngrade = async () => {
        try {
            if (!subscription?.scheduledChange?.scheduledChangeAt || !subscription.scheduledChange.stripeSubscriptionScheduleId) {
                throw new Error('No scheduled downgrade found.');
            }
            setIsCheckingOut(true);
            await releaseSubscriptionSchedule({ subscriptionScheduleId: subscription.scheduledChange.stripeSubscriptionScheduleId });
            refetchSubscription();
            toast.success('Scheduled downgrade canceled!');
        } catch (error) {
            console.error('Error canceling scheduled downgrade:', error);
            toast.error('Error canceling scheduled downgrade', {
                description: error instanceof Error ? error.message : 'Unknown error',
            });
        } finally {
            setIsCheckingOut(false);
        }
    };

    const createCheckoutSession = async () => {
        try {
            setIsCheckingOut(true);
            const stripePriceId = await getPriceId({ priceKey: selectedTier as PriceKey });
            const session = await checkout({ priceId: stripePriceId });

            if (!session?.url) {
```

## Overview

File located at `apps/web/client/src/components/ui/pricing-modal/pro-card.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
