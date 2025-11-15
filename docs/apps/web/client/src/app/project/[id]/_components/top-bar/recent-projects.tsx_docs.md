# recent-projects.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/top-bar/recent-projects.tsx`
- **Extension**: .tsx
- **Size**: 4,990 characters, 298 words, 121 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import { useEditorEngine } from '@/components/store/editor';
import { transKeys } from '@/i18n/keys';
import { api } from '@/trpc/react';
import { Routes } from '@/utils/constants';
import {
    DropdownMenuItem,
    DropdownMenuSeparator,
    DropdownMenuSub,
    DropdownMenuSubContent,
    DropdownMenuSubTrigger,
} from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { observer } from 'mobx-react-lite';
import { useTranslations } from 'next-intl';
import { useRouter } from 'next/navigation';
import { useState } from 'react';

export const RecentProjectsMenu = observer(() => {
    const editorEngine = useEditorEngine();
    const currentProjectId = editorEngine.projectId;
    const router = useRouter();
    const t = useTranslations();
    const [loadingProjectId, setLoadingProjectId] = useState<string | null>(null);

    const { data: projects, isLoading: isLoadingProjects } = api.project.list.useQuery({
        limit: 5,
        excludeProjectId: currentProjectId,
    });

    const recentProjects = projects
        ?.filter(project => project.id !== currentProjectId)
        || [];

    const handleProjectClick = async (projectId: string) => {
        setLoadingProjectId(projectId);
        router.push(`${Routes.PROJECT}/${projectId}`);
    };

    if (isLoadingProjects) {
        return (
            <DropdownMenuSub>
                <DropdownMenuSubTrigger className="cursor-pointer">
                    <div className="flex flex-row center items-center">
                        <Icons.Cube className="mr-2" />
                        {t(transKeys.projects.actions.recentProjects)}
                    </div>
                </DropdownMenuSubTrigger>
                <DropdownMenuSubContent className='ml-2'>
                    <DropdownMenuItem disabled>
                        <div className="flex flex-row center items-center">
                            <Icons.LoadingSpinner className="mr-2 w-4 h-4 animate-spin" />
                            Loading...
                        </div>
                    </DropdownMenuItem>
                </DropdownMenuSubContent>
            </DropdownMenuSub>
        );
    }

    if (!recentProjects.length) {
        return (
            <DropdownMenuSub>
                <DropdownMenuSubTrigger className="cursor-pointer">
                    <div className="flex flex-row center items-center">
                        <Icons.Cube className="mr-2" />
                        {t(transKeys.projects.actions.recentProjects)}
                    </div>
                </DropdownMenuSubTrigger>
                <DropdownMenuSubContent className='ml-2'>
                    <DropdownMenuItem disabled>
                        <div className="flex flex-row center items-center text-muted-foreground">
                            <Icons.Cube className="mr-2" />
                            {t(transKeys.projects.select.empty)}
                        </div>
                    </DropdownMenuItem>
                    <DropdownMenuSeparator />
                    <DropdownMenuItem onClick={() => router.push(Routes.PROJECTS)} className="cursor-pointer">
                        <div className="flex flex-row center items-center">
                            <Icons.Tokens className="mr-2" />
                            {t(transKeys.projects.actions.goToAllProjects)}
                        </div>
                    </DropdownMenuItem>
                </DropdownMenuSubContent>
            </DropdownMenuSub>
        );
    }

    return (
        <DropdownMenuSub>
            <DropdownMenuSubTrigger className="cursor-pointer">
                <div className="flex flex-row center items-center">
                    <Icons.Cube className="mr-2" />
                    {t(transKeys.projects.actions.recentProjects)}
                </div>
            </DropdownMenuSubTrigger>
            <DropdownMenuSubContent className="w-48 ml-2">
                {recentProjects.map((project) => (
                    <DropdownMenuItem
                        key={project.id}
                        onClick={() => handleProjectClick(project.id)}
                        disabled={loadingProjectId === project.id}
                        className="cursor-pointer"
                    >
                        <div className="flex flex-row center items-center group">
                            {loadingProjectId === project.id ? (
                                <Icons.LoadingSpinner className="mr-2 w-4 h-4 animate-spin" />
                            ) : (
                                <Icons.Cube className="mr-2" />
                            )}
                            <span className="truncate max-w-[120px]">
                                {project.name}
                            </span>
                        </div>
                    </DropdownMenuItem>
                ))}
            </DropdownMenuSubContent>
        </DropdownMenuSub>
    );
});
```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/top-bar/recent-projects.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `handleProjectClick`

### Dependencies/Imports

- `@/components/store/editor`
- `@/i18n/keys`
- `@/trpc/react`
- `@/utils/constants`
- `@onlook/ui/dropdown-menu`
- `@onlook/ui/icons`
- `mobx-react-lite`
- `next-intl`
- `next/navigation`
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
