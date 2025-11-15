# Documentation: inject.ts

## File Metadata
- **Path**: `packages/growth/src/inject.ts`
- **Type**: TypeScript
- **Size**: 6635 bytes
- **Lines**: 177

## Source Preview

```ts
import { generate, getAstFromContent, t, traverse } from '@onlook/parser';
import { type FileOperations } from '@onlook/utility';
import { getLayoutPath } from './helpers';
import { builtWithScript } from './script';

/**
 * Injects the Built with Onlook script into a Next.js layout file
 * @param projectPath Path to the project root
 * @param fileOps File operations interface
 */
export async function injectBuiltWithScript(
    projectPath: string,
    fileOps: FileOperations,
): Promise<boolean> {
    try {
        // Find the layout file - check both app/ and src/app/ directories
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
            throw new Error(`Failed to parse file in injectBuiltWithScript`);
        }

        let hasScriptImport = false;
        let scriptAdded = false;

        // Check if Script is already imported
        traverse(ast, {
            ImportDeclaration(path) {
                if (path.node.source.value === 'next/script') {
                    hasScriptImport = true;
                }
            },
        });

        // Add Script import if it doesn't exist
        if (!hasScriptImport) {
            const scriptImport = t.importDeclaration(
                [t.importDefaultSpecifier(t.identifier('Script'))],
                t.stringLiteral('next/script'),
            );

            // Find the position to insert the import
            let insertIndex = 0;
            for (let i = 0; i < ast.program.body.length; i++) {
                const node = ast.program.body[i];
                if (t.isImportDeclaration(node)) {
                    insertIndex = i + 1;
                } else {
                    break;
                }
            }

            ast.program.body.splice(insertIndex, 0, scriptImport);
        }

        // Add Script component to the body
        traverse(ast, {
            JSXElement(path) {
                // Check if this is the body element
                const openingElement = path.node.openingElement;
                if (
                    t.isJSXIdentifier(openingElement.name) &&
                    openingElement.name.name.toLowerCase() === 'body'
                ) {
                    // Check if Script is already added
                    const hasScript = path.node.children.some(
                        (child) =>
                            t.isJSXElement(child) &&
                            t.isJSXIdentifier(child.openingElement.name) &&
                            child.openingElement.name.name === 'Script' &&
                            child.openingElement.attributes.some(
                                (attr) =>
                                    t.isJSXAttribute(attr) &&
                                    t.isJSXIdentifier(attr.name) &&
                                    attr.name.name === 'src' &&
                                    t.isStringLiteral(attr.value) &&
                                    attr.value.value === '/builtwith.js',
                            ),
                    );

                    if (!hasScript) {
                        // Create Script element
                        const scriptElement = t.jsxElement(
                            t.jsxOpeningElement(
                                t.jsxIdentifier('Script'),
                                [
```

## Overview

File located at `packages/growth/src/inject.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
