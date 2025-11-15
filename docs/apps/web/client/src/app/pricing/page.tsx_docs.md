# Documentation: page.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/pricing/page.tsx`
- **Type**: TypeScript
- **Size**: 8576 bytes
- **Lines**: 184

## Source Preview

```tsx
'use client';

import { Button } from '@onlook/ui/button';
import { Icons, type IconProps } from '@onlook/ui/icons';
import { AuthModal } from '../_components/auth-modal';
import { CTASection } from '../_components/landing-page/cta-section';
import { WebsiteLayout } from '../_components/website-layout';
import { FAQSection } from '../_components/landing-page/faq-section';
import { ExternalRoutes } from '@/utils/constants';
import Link from 'next/link';

const HIGHLIGHTED_FEATURES = [
    {
        icon: 'FilePlus',
        title: 'Project Templates',
        description: 'Save and reuse your projects as templates across your team',
    },
    {
        icon: 'Branch',
        title: 'Branching & Version Control',
        description: 'Create and manage branches for your projects with full version history',
    },
    {
        icon: 'Component',
        title: 'Your Real Design system',
        description: 'Bring your real components in Onlook and use them in your projects',
    },
    {
        icon: 'Brand',
        title: 'Theming & Branding',
        description: 'Centralized design tokens, color palettes, and typography management',
    },
    {
        icon: 'Layers',
        title: 'Built like a design tool',
        description: 'Navigate your React component tree with precise control over every element',
    },
    {
        icon: 'Sparkles',
        title: 'Unlimited AI Chat',
        description: 'Get instant help and generate code with unlimited AI-powered assistance',
    },
    {
        icon: 'GitHubLogo',
        title: 'Open Source',
        description: 'Built with the community. Customize and extend for your team\'s needs',
    },
    {
        icon: 'Globe',
        title: 'Custom Domains',
        description: 'Deploy your projects to your own internal domain',
    },
    {
        icon: 'LockClosed',
        title: 'Advanced Security',
        description: 'SSO (SAML/OAuth), advanced security controls, audit logs, and admin controls',
    },
];

const ENTERPRISE_FEATURES = [
    'Unlimited projects',
    'Custom integrations',
    'Advanced usage analytics',
    'Early access to new features',
    'Dedicated support',
    'Account manager',
    'Dedicated Slack channel',
    'Technical onboarding',
];

export default function PricingPage() {
    const handleContactUs = () => {
        const subject = encodeURIComponent('[Team Inquiry]: Getting Started with Onlook');
        const body = encodeURIComponent(`Hi Daniel,

I'm interested in setting up Onlook for our team.

Looking forward to hearing from you.

Best regards,
[Your name]`);

        window.location.href = `mailto:daniel@onlook.com?subject=${subject}&body=${body}`;
    };

    return (
        <WebsiteLayout showFooter={true}>
            <div className="w-full max-w-6xl mx-auto flex flex-col items-center px-8">
                <div className="text-left mb-12 mt-24 w-full">
                    <h1 className="text-foreground text-5xl font-light mb-4">Pricing</h1>
                    <p className="text-muted-foreground text-regular">Equip your product team with the power of AI</p>
                </div>

                {/* Enterprise Section */}
                <div className="w-full max-w-6xl mx-auto">
                    <div className="border border-border-primary rounded-lg p-8 sm:p-12">
                        <div className="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-6 mb-8">
                            <div className="text-left">
                                <h2 className="text-3xl sm:text-4xl font-light text-foreground mb-3">For Teams</h2>
                                <p className="text-regular text-foreground-secondary">Custom pricing tailored to your team's needs</p>
```

## Overview

File located at `apps/web/client/src/app/pricing/page.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
