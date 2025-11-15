# Documentation: file-templates.ts

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/shared/file-templates.ts`
- **Type**: TypeScript
- **Size**: 4825 bytes
- **Lines**: 216

## Source Preview

```ts
import path from 'path';

function generatePascalCaseName(fileName: string, extension: string): string {
    const baseName = path.basename(fileName, extension)
        .split(/[-_]/)
        .filter(word => word.length > 0) // Filter out empty words
        .map(word => word.charAt(0).toUpperCase() + word.slice(1).toLowerCase())
        .join('');

    return baseName || 'Component';
}

export const FILE_TEMPLATES = {
    // React TypeScript Component
    '.tsx': (fileName: string) => {
        const componentName = generatePascalCaseName(fileName, '.tsx');

        return `import { type ReactNode } from 'react'

type ${componentName}Props = {
    className?: string
    children?: ReactNode
}

export default function ${componentName}({ className, children }: ${componentName}Props) {
    return (
        <div className={className}>
            {children || <h1>Hello from ${componentName}</h1>}
        </div>
    )
}
`;
    },
    // TypeScript Module
    '.ts': (fileName: string) => {
        const functionName = generatePascalCaseName(fileName, '.ts');

        return `export interface ${functionName}Options {
    // Add your interface properties here
}

export defaultfunction ${functionName}(options?: ${functionName}Options): void {
    // Add your logic here
}
`;
    },
    // JavaScript Function
    '.js': (fileName: string) => {
        const functionName = generatePascalCaseName(fileName, '.js');

        return `export default function ${functionName}() {
    // Add your logic here
}
`;
    },

    // CSS Stylesheet
    '.css': (fileName: string) => {
        const className = path.basename(fileName, '.css').toLowerCase().replace(/[^a-z0-9]/g, '-');

        return `
.${className} {
    /* Add your styles here */
}

.${className}__element {
    /* BEM methodology example */
}

.${className}--modifier {
    /* Modifier styles */
}
`;
    },

    // SCSS Stylesheet
    '.scss': (fileName: string) => {
        const className = path.basename(fileName, '.scss').toLowerCase().replace(/[^a-z0-9]/g, '-');

        return `.${className} {
    // Add your styles here
    
    &__element {
        // Nested element styles
    }
    
    &--modifier {
        // Modifier styles
    }
    
    &:hover {
        // Hover styles
    }
}
`;
    },

    // JSON Data
    '.json': () => `{
    "properties": {}
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/shared/file-templates.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
