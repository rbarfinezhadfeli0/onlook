# Documentation: next-config.ts

## File Metadata
- **Path**: `packages/parser/src/code-edit/next-config.ts`
- **Type**: TypeScript
- **Size**: 8879 bytes
- **Lines**: 249

## Source Preview

```ts
import type { FileOperations } from '@onlook/utility';
import { CUSTOM_OUTPUT_DIR, JS_FILE_EXTENSIONS } from '@onlook/constants';

import type { T } from '../packages';
import { genASTParserOptionsByFileExtension } from '../helpers';
import { generate, parse, t, traverse } from '../packages';

enum CONFIG_BASE_NAME {
    NEXTJS = 'next.config',
    WEBPACK = 'webpack.config',
    VITEJS = 'vite.config',
}

const addConfigProperty = (
    ast: T.File,
    propertyName: string,
    propertyValue: T.Expression,
): boolean => {
    let propertyExists = false;

    traverse(ast, {
        ObjectExpression(path) {
            // Check if this ObjectExpression is part of an export or variable declaration
            // related to 'nextConfig'. This is a heuristic to find the main config object.
            let isConfigObject = false;

            // Skip objects that are property values (like options: {})
            if (t.isObjectProperty(path.parent) && path.parent.value === path.node) {
                return;
            }

            //
            // case: `module.exports = { ... }`
            //
            if (
                t.isAssignmentExpression(path.parent) &&
                t.isMemberExpression(path.parent.left) &&
                t.isIdentifier(path.parent.left.object, { name: 'module' }) &&
                t.isIdentifier(path.parent.left.property, { name: 'exports' })
            ) {
                isConfigObject = true;
            }

            //
            // case: `export default { ... }`
            //
            if (t.isExportDefaultDeclaration(path.parent)) {
                isConfigObject = true;
            }

            //
            // case: `const nextConfig = { ... }` or `const somethingElse = { ... }`
            //
            if (t.isVariableDeclarator(path.parent) && t.isIdentifier(path.parent.id)) {
                // More specific check - look for common Next.js config variable names
                const varName = path.parent.id.name.toLowerCase();
                if (
                    varName.includes('config') ||
                    varName === 'somethingelse' ||
                    varName.includes('next')
                ) {
                    isConfigObject = true;
                }
            }

            //
            // case: `module.exports = () => { return { ... } }`
            //
            if (t.isReturnStatement(path.parent)) {
                // This is a bit of a weak check, but should work for most cases.
                isConfigObject = true;
            }

            //
            // case: `module.exports = withSomePlugin({ ... })`
            //
            if (t.isCallExpression(path.parent) && t.isIdentifier(path.parent.callee)) {
                // Only treat as config object if this is the first argument to the call
                // and this call is being assigned/exported (not a nested plugin setup)
                if (path.parent.arguments[0] === path.node) {
                    // Check if this call is being exported or assigned to module.exports
                    if (
                        t.isAssignmentExpression(path.parentPath?.parent) ||
                        t.isExportDefaultDeclaration(path.parentPath?.parent)
                    ) {
                        isConfigObject = true;
                    }
                }
            }

            if (!isConfigObject) {
                return; // Not the config object, skip.
            }

            const properties = path.node.properties;
            let hasProperty = false;

            // Check if property already exists
            properties.forEach((prop) => {
                if (t.isObjectProperty(prop) && t.isIdentifier(prop.key, { name: propertyName })) {
```

## Overview

File located at `packages/parser/src/code-edit/next-config.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
