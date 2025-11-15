# Documentation: helpers.ts

## File Metadata
- **Path**: `packages/parser/src/helpers.ts`
- **Type**: TypeScript
- **Size**: 1405 bytes
- **Lines**: 54

## Source Preview

```ts
import type { T } from './packages';
import { t } from './packages';

export function isReactFragment(openingElement: T.JSXOpeningElement): boolean {
    const name = openingElement.name;

    if (t.isJSXIdentifier(name)) {
        return name.name === 'Fragment';
    }

    if (t.isJSXMemberExpression(name)) {
        return (
            t.isJSXIdentifier(name.object) &&
            name.object.name === 'React' &&
            t.isJSXIdentifier(name.property) &&
            name.property.name === 'Fragment'
        );
    }

    return false;
}

export function isColorsObjectProperty(path: any): boolean {
    return (
        path.parent.type === 'ObjectExpression' &&
        path.node.key.type === 'Identifier' &&
        path.node.key.name === 'colors' &&
        path.node.value.type === 'ObjectExpression'
    );
}

export function isObjectExpression(node: any): node is T.ObjectExpression {
    return node.type === 'ObjectExpression';
}

export const genASTParserOptionsByFileExtension = (
    fileExtension: string,
    sourceType = 'module',
): object => {
    switch (fileExtension) {
        case '.ts':
            return {
                sourceType: sourceType,
                plugins: ['typescript'],
            };
        case '.js':
        case '.mjs':
        case '.cjs':
        default:
            return {
                sourceType: sourceType,
            };
    }
};
```

## Overview

File located at `packages/parser/src/helpers.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
