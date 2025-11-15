# Documentation: with-project.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/ui/settings-modal/with-project.tsx`
- **Type**: TypeScript
- **Size**: 13569 bytes
- **Lines**: 263

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { useStateManager } from '@/components/store/state';
import type { PageNode } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { Separator } from '@onlook/ui/separator';
import { Tooltip, TooltipContent, TooltipTrigger } from '@onlook/ui/tooltip';
import { cn } from '@onlook/ui/utils';
import { capitalizeFirstLetter } from '@onlook/utility';
import { observer } from 'mobx-react-lite';
import { AnimatePresence, motion } from 'motion/react';
import { useEffect, useMemo, useRef, useState } from 'react';
import DomainTab from './domain';
import { SettingsTabValue, type SettingTab } from './helpers';
import { PreferencesTab } from './preferences-tab';
import { ProjectTab } from './project';
import { SiteTab } from './site';
import { PageTab } from './site/page';
import { SubscriptionTab } from './subscription-tab';
import { VersionsTab } from './versions';

function TruncatedLabelWithTooltip({ label }: { label: string }) {
    const [isTruncated, setIsTruncated] = useState(false);
    const spanRef = useRef<HTMLSpanElement>(null);
    useEffect(() => {
        const el = spanRef.current;
        if (el) {
            setIsTruncated(el.scrollWidth > el.clientWidth);
        }
    }, [label]);
    return isTruncated ? (
        <Tooltip>
            <TooltipTrigger asChild>
                <span ref={spanRef} className="truncate">
                    {label}
                </span>
            </TooltipTrigger>
            <TooltipContent side='right'>
                {label}
            </TooltipContent>
        </Tooltip>
    ) : (
        <span ref={spanRef} className="truncate">{label}</span>
    );
}

export const SettingsModalWithProjects = observer(() => {
    const editorEngine = useEditorEngine();
    const stateManager = useStateManager();
    const pagesManager = editorEngine.pages;

    const flattenPages = useMemo(() => {
        return pagesManager.tree.reduce((acc, page) => {
            const flattenNode = (node: typeof page) => {
                if (node.children?.length) {
                    node.children.forEach((child) => flattenNode(child));
                } else {
                    acc.push(node);
                }
            };
            flattenNode(page);
            return acc;
        }, [] as PageNode[]);
    }, [pagesManager.tree]);

    const globalTabs: SettingTab[] = [
        {
            label: SettingsTabValue.PREFERENCES,
            icon: <Icons.Person className="mr-2 h-4 w-4" />,
            component: <PreferencesTab />,
        },
        {
            label: SettingsTabValue.SUBSCRIPTION,
            icon: <Icons.CreditCard className="mr-2 h-4 w-4" />,
            component: <SubscriptionTab />,
        },
    ];

    const projectTabs: SettingTab[] = [
        {
            label: SettingsTabValue.SITE,
            icon: <Icons.File className="mr-2 h-4 w-4" />,
            component: <SiteTab />,
        },
        {
            label: SettingsTabValue.DOMAIN,
            icon: <Icons.Globe className="mr-2 h-4 w-4" />,
            component: <DomainTab />,
        },
        {
            label: SettingsTabValue.PROJECT,
            icon: <Icons.Gear className="mr-2 h-4 w-4" />,
            component: <ProjectTab />,
        },
        {
            label: SettingsTabValue.VERSIONS,
            icon: <Icons.Code className="mr-2 h-4 w-4" />,
            component: <VersionsTab />,
        },
    ];
```

## Overview

File located at `apps/web/client/src/components/ui/settings-modal/with-project.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
