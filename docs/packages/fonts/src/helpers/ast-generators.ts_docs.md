# Documentation: ast-generators.ts

## File Metadata
- **Path**: `packages/fonts/src/helpers/ast-generators.ts`
- **Type**: TypeScript
- **Size**: 7259 bytes
- **Lines**: 198

## Source Preview

```ts
import { camelCase } from 'lodash';

import type { Font, FontConfig } from '@onlook/models';
import type { T } from '@onlook/parser';
import { t } from '@onlook/parser';

/**
 * Creates an AST object expression containing font configuration properties for Google Fonts.
 * Generates the configuration object with subsets, weights, styles, CSS variable name, and display strategy.
 *
 * @param font - The font object containing metadata like subsets, weights, styles, and variable name
 * @returns AST object expression with font configuration properties (subsets, weight, style, variable, display)
 *
 * @example
 * // Input font: { subsets: ['latin'], weight: ['400', '700'], styles: ['normal'], variable: '--font-inter' }
 * // Generated output:
 * {
 *   subsets: ['latin'],
 *   weight: ['400', '700'],
 *   style: ['normal'],
 *   variable: '--font-inter',
 *   display: 'swap'
 * }
 */
function createFontConfigAst(font: Font): T.ObjectExpression {
    return t.objectExpression([
        t.objectProperty(
            t.identifier('subsets'),
            t.arrayExpression(font.subsets.map((s) => t.stringLiteral(s))),
        ),
        t.objectProperty(
            t.identifier('weight'),
            t.arrayExpression((font.weight ?? []).map((w) => t.stringLiteral(w))),
        ),
        t.objectProperty(
            t.identifier('style'),
            t.arrayExpression((font.styles ?? []).map((s) => t.stringLiteral(s))),
        ),
        t.objectProperty(t.identifier('variable'), t.stringLiteral(font.variable)),
        t.objectProperty(t.identifier('display'), t.stringLiteral('swap')),
    ]);
}

/**
 * Creates an AST object property for Tailwind CSS fontFamily configuration.
 * Generates a fontFamily property with the font ID as key and an array containing
 * the CSS variable reference and a fallback font.
 *
 * @param font - The font object containing the ID and variable name
 * @returns AST object property for fontFamily configuration with CSS variable and fallback
 *
 * @example
 * // Input font: { id: 'inter', variable: '--font-inter' }
 * // Generated output:
 * fontFamily: {
 *   inter: ['var(--font-inter)', 'sans-serif']
 * }
 */
export function createFontFamilyProperty(font: Font): T.ObjectProperty {
    return t.objectProperty(
        t.identifier('fontFamily'),
        t.objectExpression([
            t.objectProperty(
                t.identifier(font.id),
                t.arrayExpression([
                    t.stringLiteral(`var(${font.variable})`),
                    t.stringLiteral('sans-serif'),
                ]),
            ),
        ]),
    );
}

/**
 * Creates a complete export declaration for a Google Font variable.
 * Generates a camelCase variable name, creates the font configuration object,
 * and wraps it in a const declaration with export statement.
 *
 * @param font - The font object containing family name, ID, and configuration
 * @returns AST export declaration with const variable assignment for the font
 *
 * @example
 * // Input font: { id: 'inter-tight', family: 'Inter Tight', subsets: ['latin'], weight: ['400'], variable: '--font-inter-tight' }
 * // Generated output:
 * export const interTight = Inter_Tight({
 *   subsets: ['latin'],
 *   weight: ['400'],
 *   style: [],
 *   variable: '--font-inter-tight',
 *   display: 'swap'
 * });
 */
export function generateFontVariableExport(font: Font): T.ExportNamedDeclaration {
    const fontName = camelCase(font.id);
    const importName = font.family.replace(/\s+/g, '_');
    // Create the AST nodes for the new font
    const fontConfigObject = createFontConfigAst(font);

    const fontDeclaration = t.variableDeclaration('const', [
        t.variableDeclarator(
```

## Overview

File located at `packages/fonts/src/helpers/ast-generators.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
