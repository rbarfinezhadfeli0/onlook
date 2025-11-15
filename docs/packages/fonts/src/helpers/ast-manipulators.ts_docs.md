# Documentation: ast-manipulators.ts

## File Metadata
- **Path**: `packages/fonts/src/helpers/ast-manipulators.ts`
- **Type**: TypeScript
- **Size**: 17023 bytes
- **Lines**: 482

## Source Preview

```ts
import type { Font } from '@onlook/models';
import type { NodePath, T } from '@onlook/parser';
import { createAndInsertImport } from '@onlook/fonts';
import { generate, getAstFromContent, t, traverse } from '@onlook/parser';

import { createFontFamilyProperty } from './ast-generators';
import {
    hasPropertyName,
    isTailwindThemeProperty,
    isValidLocalFontDeclaration,
} from './validators';

/**
 * Finds the fontFamily property within the Tailwind theme structure.
 * Navigates through theme -> extend -> fontFamily path and returns the relevant objects.
 *
 * @param themeValue - The theme object expression
 * @returns Object containing extend property, fontFamily property, and fontFamily value, or null if not found
 */
function findFontFamilyInTheme(themeValue: T.ObjectExpression): {
    extendValue: T.ObjectExpression | null;
    fontFamilyProperty: T.ObjectProperty | null;
    fontFamilyValue: T.ObjectExpression | null;
} {
    const extendProperty = themeValue.properties.find((prop) => hasPropertyName(prop, 'extend'));

    if (!extendProperty || !t.isObjectProperty(extendProperty)) {
        return {
            extendValue: null,
            fontFamilyProperty: null,
            fontFamilyValue: null,
        };
    }

    const extendValue = extendProperty.value;

    if (!t.isObjectExpression(extendValue)) {
        return {
            extendValue: null,
            fontFamilyProperty: null,
            fontFamilyValue: null,
        };
    }

    // Look for fontFamily within extend
    const fontFamilyProperty = extendValue.properties.find((prop) =>
        hasPropertyName(prop, 'fontFamily'),
    );

    if (!fontFamilyProperty || !t.isObjectProperty(fontFamilyProperty)) {
        return {
            extendValue,
            fontFamilyProperty: null,
            fontFamilyValue: null,
        };
    }

    const fontFamilyValue = fontFamilyProperty.value;

    if (!t.isObjectExpression(fontFamilyValue)) {
        return {
            extendValue,
            fontFamilyProperty,
            fontFamilyValue: null,
        };
    }

    return {
        extendValue,
        fontFamilyProperty,
        fontFamilyValue,
    };
}

/**
 * Checks if a declaration is a localFont declaration that should be preserved
 */
function isPreservedLocalFontDeclaration(
    declaration: T.VariableDeclarator,
    fontIdToRemove: string,
): boolean {
    return (
        declaration &&
        t.isIdentifier(declaration.id) &&
        declaration.id.name !== fontIdToRemove &&
        t.isCallExpression(declaration.init) &&
        t.isIdentifier(declaration.init.callee) &&
        declaration.init.callee.name === 'localFont'
    );
}

/**
 * Checks if a declaration is the target font to be removed
 */
function isTargetFontDeclaration(
    declaration: T.VariableDeclarator,
    fontIdToRemove: string,
): boolean {
    return declaration && t.isIdentifier(declaration.id) && declaration.id.name === fontIdToRemove;
}
```

## Overview

File located at `packages/fonts/src/helpers/ast-manipulators.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
