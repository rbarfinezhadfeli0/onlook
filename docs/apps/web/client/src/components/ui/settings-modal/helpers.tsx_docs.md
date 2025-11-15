# Documentation: helpers.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/ui/settings-modal/helpers.tsx`
- **Type**: TypeScript
- **Size**: 427 bytes
- **Lines**: 19

## Source Preview

```tsx
export enum SettingsTabValue {
    DOMAIN = 'domain',
    PROJECT = 'project',
    PREFERENCES = 'account',
    SUBSCRIPTION = 'subscription',
    VERSIONS = 'versions',
    ADVANCED = 'advanced',
    SITE = 'site',
}

export interface SettingTab {
    label: SettingsTabValue | string;
    icon: React.ReactNode;
    component: React.ReactNode;
}

export const ComingSoonTab = () => {
    return <div>Coming soon...</div>;
};
```

## Overview

File located at `apps/web/client/src/components/ui/settings-modal/helpers.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
