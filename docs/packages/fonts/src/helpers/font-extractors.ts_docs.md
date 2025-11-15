# Documentation: font-extractors.ts

## File Metadata
- **Path**: `packages/fonts/src/helpers/font-extractors.ts`
- **Type**: TypeScript
- **Size**: 11293 bytes
- **Lines**: 283

## Source Preview

```ts
import type { Font } from '@onlook/models';
import type { T } from '@onlook/parser';
import { generate, getAstFromContent, t, traverse } from '@onlook/parser';

import { removeFontsFromClassName } from './class-utils';

/**
 * Parses source code to extract all font configurations from import statements and variable declarations.
 * Scans for both Google Fonts and local fonts, building a comprehensive list of font metadata
 * including subsets, weights, styles, and CSS variables. Handles Next.js font patterns.
 *
 * @param content - The source code content to parse and extract fonts from
 * @returns Array of Font objects containing extracted font configurations
 */
export const parseFontDeclarations = (content: string): Font[] => {
    const ast = getAstFromContent(content);
    if (!ast) {
        throw new Error(`Failed to parse file in parseFontDeclarations`);
    }

    const fontImports: Record<string, string> = {};
    const fonts: Font[] = [];

    traverse(ast, {
        // Extract font imports from 'next/font/google' and 'next/font/local'
        ImportDeclaration(path) {
            const source = path.node.source.value;
            if (source === 'next/font/google') {
                path.node.specifiers.forEach((specifier) => {
                    if (t.isImportSpecifier(specifier) && t.isIdentifier(specifier.imported)) {
                        fontImports[specifier.imported.name] = specifier.imported.name;
                    }
                });
            } else if (source === 'next/font/local') {
                path.node.specifiers.forEach((specifier) => {
                    if (t.isImportDefaultSpecifier(specifier) && t.isIdentifier(specifier.local)) {
                        fontImports[specifier.local.name] = 'localFont';
                    }
                });
            }
        },

        VariableDeclaration(path) {
            const parentNode = path.parent;
            if (!t.isExportNamedDeclaration(parentNode)) {
                return;
            }

            path.node.declarations.forEach((declarator) => {
                if (!t.isIdentifier(declarator.id) || !declarator.init) {
                    return;
                }

                const fontId = declarator.id.name;

                if (t.isCallExpression(declarator.init)) {
                    const callee = declarator.init.callee;

                    let fontType = '';
                    if (t.isIdentifier(callee) && fontImports[callee.name]) {
                        fontType = fontImports[callee.name] ?? '';
                    }

                    const configArg = declarator.init.arguments[0];
                    if (t.isObjectExpression(configArg)) {
                        const fontConfig = buildFontConfiguration(fontId, fontType, configArg);
                        fonts.push(fontConfig);
                    }
                }
            });
        },
    });

    return fonts;
};

/**
 * Converts an AST object expression into a structured Font configuration object.
 * Extracts font properties like subsets, weights, styles, and CSS variables,
 * handling both Google Fonts and local font configurations with different property structures.
 *
 * @param fontId - The font identifier/variable name
 * @param fontType - The type of font ('localFont' for local fonts, font name for Google Fonts)
 * @param configArg - The AST object expression containing font configuration properties
 * @returns Font object with extracted configuration metadata
 */
export function buildFontConfiguration(
    fontId: string,
    fontType: string,
    configArg: T.ObjectExpression,
): Font {
    const fontConfig: Record<string, any> = {
        id: fontId,
        family: fontType === 'localFont' ? fontId : fontType.replace(/_/g, ' '),
        type: fontType === 'localFont' ? 'local' : 'google',
        subsets: [],
        weight: [],
        styles: [],
        variable: '',
    };
```

## Overview

File located at `packages/fonts/src/helpers/font-extractors.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
