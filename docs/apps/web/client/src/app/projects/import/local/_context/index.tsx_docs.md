# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/import/local/_context/index.tsx`
- **Type**: TypeScript
- **Size**: 11233 bytes
- **Lines**: 338

## Source Preview

```tsx
'use client';

import { useRouter } from 'next/navigation';
import type { ReactNode } from 'react';
import { createContext, useContext, useState } from 'react';

import type { Provider } from '@onlook/code-provider';
import { CodeProvider, createCodeProviderClient } from '@onlook/code-provider';
import { NEXT_JS_FILE_EXTENSIONS, SandboxTemplates, Templates } from '@onlook/constants';
import { RouterType } from '@onlook/models';
import { isTargetFile } from '@onlook/utility';

import type { NextJsProjectValidation, ProcessedFile } from '@/app/projects/types';
import { ProcessedFileType } from '@/app/projects/types';
import { api } from '@/trpc/react';
import { Routes } from '@/utils/constants';

export interface Project {
    name: string;
    folderPath: string;
    files: ProcessedFile[];
}

interface ProjectCreationContextValue {
    // State
    currentStep: number;
    projectData: Partial<Project>;
    direction: number;
    isFinalizing: boolean;
    totalSteps: number;

    // Actions
    error: string | null;
    setProjectData: (newData: Partial<Project>) => void;
    nextStep: () => void;
    prevStep: () => void;
    setCurrentStep: (step: number) => void;
    setDirection: (direction: number) => void;
    resetProjectData: () => void;
    retry: () => void;
    cancel: () => void;
    validateNextJsProject: (files: ProcessedFile[]) => Promise<NextJsProjectValidation>;
}

const ProjectCreationContext = createContext<ProjectCreationContextValue | undefined>(undefined);

export function detectPortFromPackageJson(packageJsonFile: ProcessedFile | undefined): number {
    const defaultPort = 3000;

    if (
        !packageJsonFile ||
        typeof packageJsonFile.content !== 'string' ||
        packageJsonFile.type !== ProcessedFileType.TEXT
    ) {
        return defaultPort;
    }

    try {
        const pkg = JSON.parse(packageJsonFile.content) as Record<string, unknown>;
        const scripts = pkg.scripts as Record<string, string> | undefined;
        const devScript = scripts?.dev;

        if (!devScript || typeof devScript !== 'string') {
            return defaultPort;
        }

        const portRegex = /(?:PORT=|--port[=\s]|-p\s*?)(\d+)/;
        const portMatch = portRegex.exec(devScript);

        if (portMatch?.[1]) {
            const port = parseInt(portMatch[1], 10);
            if (port > 0 && port <= 65535) {
                return port;
            }
        }

        return defaultPort;
    } catch (error: unknown) {
        const errorMessage = error instanceof Error ? error.message : 'Unknown error';
        console.warn('Failed to parse package.json for port detection:', errorMessage);
        return defaultPort;
    }
}

interface ProjectCreationProviderProps {
    children: ReactNode;
    totalSteps: number;
}

export const ProjectCreationProvider = ({ children, totalSteps }: ProjectCreationProviderProps) => {
    const router = useRouter();
    const [currentStep, setCurrentStep] = useState(0);
    const [projectData, setProjectDataState] = useState<Partial<Project>>({
        name: '',
        folderPath: '',
        files: [],
    });
    const [error, setError] = useState<string | null>(null);
    const [direction, setDirection] = useState(0);
    const [isFinalizing, setIsFinalizing] = useState(false);
```

## Overview

File located at `apps/web/client/src/app/projects/import/local/_context/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
