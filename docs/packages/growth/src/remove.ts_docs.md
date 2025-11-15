# Documentation: remove.ts

## File Metadata
- **Path**: `packages/growth/src/remove.ts`
- **Type**: TypeScript
- **Size**: 7471 bytes
- **Lines**: 190

## Source Preview

```ts
import type { T } from '@onlook/parser';
import type { FileOperations } from '@onlook/utility';
import { generate, getAstFromContent, t, traverse } from '@onlook/parser';

import { getLayoutPath } from './helpers';

/**
 * Removes the Built with Onlook script from a Next.js layout file
 * @param projectPath Path to the project root
 * @param fileOps File operations interface
 */
export async function removeBuiltWithScriptFromLayout(
    projectPath: string,
    fileOps: FileOperations,
): Promise<boolean> {
    try {
        const layoutPath = await getLayoutPath(projectPath, fileOps.fileExists);
        if (!layoutPath) {
            console.error('Layout file not found');
            return false;
        }

        // Read the layout file
        const layoutContent = await fileOps.readFile(layoutPath);
        if (!layoutContent) {
            console.error('Failed to read layout file');
            return false;
        }

        // Parse the layout file
        const ast = getAstFromContent(layoutContent);
        if (!ast) {
            throw new Error(`Failed to parse file ${layoutPath}`);
        }

        let scriptImportRemoved = false;
        let scriptElementRemoved = false;
        let hasOtherScriptElements = false;

        // Remove Script component from the body
        traverse(ast, {
            JSXElement(path) {
                // Check if this is the body element
                const openingElement = path.node.openingElement;
                if (
                    t.isJSXIdentifier(openingElement.name) &&
                    openingElement.name.name.toLowerCase() === 'body'
                ) {
                    // Find and remove the Script element for builtwith.js
                    const children = path.node.children;
                    // Remove all <Script src="/builtwith.js" ... /> elements
                    for (let i = 0; i < children.length;) {
                        const child = children[i];
                        if (
                            t.isJSXElement(child) &&
                            t.isJSXIdentifier(child.openingElement.name) &&
                            child.openingElement.name.name === 'Script'
                        ) {
                            // Check if this is the builtwith.js script
                            const hasSrcAttr = child.openingElement.attributes.some(
                                (attr) =>
                                    t.isJSXAttribute(attr) &&
                                    t.isJSXIdentifier(attr.name) &&
                                    attr.name.name === 'src' &&
                                    t.isStringLiteral(attr.value) &&
                                    attr.value.value === '/builtwith.js',
                            );

                            if (hasSrcAttr) {
                                // Remove this Script element
                                children.splice(i, 1);

                                // Also remove whitespace/newline nodes before/after if they exist
                                if (
                                    i > 0 &&
                                    t.isJSXText(children[i - 1]) &&
                                    (children[i - 1] as T.JSXText).value.trim() === ''
                                ) {
                                    children.splice(i - 1, 1);
                                    i--;
                                }
                                if (
                                    i < children.length &&
                                    t.isJSXText(children[i]) &&
                                    (children[i] as T.JSXText).value.trim() === ''
                                ) {
                                    children.splice(i, 1);
                                }

                                scriptElementRemoved = true;
                                continue; // Don't increment i, as we just removed an element
                            }
                        }
                        i++;
                    }
                }
            },
        });

        // After removal, check if any <Script> elements remain in the entire AST
```

## Overview

File located at `packages/growth/src/remove.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
