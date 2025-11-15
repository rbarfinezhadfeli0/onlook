# Documentation: layout-manager.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/font/layout-manager.ts`
- **Type**: TypeScript
- **Size**: 11629 bytes
- **Lines**: 370

## Source Preview

```ts
import { camelCase } from 'lodash';

import {
    addFontImportToFile,
    createStringLiteralWithFont,
    findFontClass,
    getFontRootElements,
    removeFontImportFromFile,
    removeFontsFromClassName,
    updateClassNameWithFontVar,
    updateTemplateLiteralWithFontClass,
} from '@onlook/fonts';
import type { CodeDiff, Font } from '@onlook/models';
import type { T } from '@onlook/parser';
import { generate, getAstFromContent, t, traverse } from '@onlook/parser';

import type { EditorEngine } from '../engine';
import { normalizePath } from '../sandbox/helpers';

const fontImportPath = './fonts';

export const addFontVariableToRootLayout = async (
    fontId: string,
    editorEngine: EditorEngine,
): Promise<boolean> => {
    try {
        const context = await getLayoutContext(editorEngine);
        if (!context) return false;

        const { layoutPath, targetElements } = context;

        const fontName = camelCase(fontId);
        let hasUpdated = false;

        const results = await traverseClassName(layoutPath, targetElements, editorEngine);
        if (!results) return false;
        const { classNameAttrs, elementsFound, ast } = results;

        if (elementsFound) {
            for (const classNameAttr of classNameAttrs) {
                const updated = updateClassNameWithFontVar(classNameAttr, fontName);
                if (updated) {
                    hasUpdated = true;
                }
            }
        }

        if (hasUpdated) {
            if (ast) {
                const newContent = addFontImportToFile(fontImportPath, fontName, ast);
                if (!newContent) {
                    return false;
                }
                await editorEngine.activeSandbox.writeFile(layoutPath, newContent);
                return true;
            }
        }
        return false;
    } catch (error) {
        console.error(`Error adding font variable to layout:`, error);
        return false;
    }
}

/**
 * Removes a font variable from the layout file
 */
export const removeFontVariableFromRootLayout = async (
    fontId: string,
    editorEngine: EditorEngine,
): Promise<boolean> => {
    try {
        const context = await getLayoutContext(editorEngine);
        if (!context) return false;
        const { layoutPath, targetElements } = context;

        let hasUpdated = false;
        const fontName = camelCase(fontId);

        // Traverse the className attributes in the layout file
        // and remove the font variable from the className attributes
        const results = await traverseClassName(
            layoutPath,
            targetElements,
            editorEngine,
            true, // Should check all elements
        );

        if (!results) return false;
        const { classNameAttrs, elementsFound, ast } = results;

        if (elementsFound) {
            for (const classNameAttr of classNameAttrs) {
                const updated = removeFontsFromClassName(classNameAttr, {
                    fontIds: [fontName],
                });
                if (updated) {
                    hasUpdated = true;
                }
            }
```

## Overview

File located at `apps/web/client/src/components/store/editor/font/layout-manager.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
