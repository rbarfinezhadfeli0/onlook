# Documentation: class-utils.ts

## File Metadata
- **Path**: `packages/fonts/src/helpers/class-utils.ts`
- **Type**: TypeScript
- **Size**: 14736 bytes
- **Lines**: 467

## Source Preview

```ts
import type { T } from '@onlook/parser';
import { t } from '@onlook/parser';

const FONT_WEIGHT_REGEX =
    /font-(thin|extralight|light|normal|medium|semibold|bold|extrabold|black)/;

type FontRemovalOptions = {
    fontIds?: string[];
    removeAll?: boolean;
};

/**
 * Helper function to find font class in a string of class names
 */
export function findFontClass(classString: string): string | null {
    if (!classString) return null;
    const fontClassMatch = /font-([a-zA-Z0-9_-]+)/.exec(classString);
    return fontClassMatch?.[1] ?? null;
}

/**
 * Filters out font-related classes from a className string, keeping only font weight classes
 */
export function filterFontClasses(className: string): string[] {
    return className.split(' ').filter((c) => !c.startsWith('font-') || FONT_WEIGHT_REGEX.exec(c));
}

/**
 * Helper function to create a string literal with a font class
 */
export function createStringLiteralWithFont(
    fontClassName: string,
    originalClassName: string,
): T.StringLiteral {
    // Check if there's already a font class
    const classes = originalClassName.split(' ');
    const fontClassIndex = classes.findIndex((cls) => cls.startsWith('font-'));

    if (fontClassIndex >= 0) {
        classes[fontClassIndex] = fontClassName;
    } else {
        classes.unshift(fontClassName);
    }

    return t.stringLiteral(classes.join(' ').trim());
}

/**
 * Helper function to create a template literal that includes a font variable
 */
export function createTemplateLiteralWithFont(
    fontVarExpr: T.Expression,
    originalExpr: T.Expression,
): T.TemplateLiteral {
    if (t.isStringLiteral(originalExpr)) {
        const quasis = [
            t.templateElement({ raw: '', cooked: '' }, false),
            t.templateElement(
                {
                    raw: ' ' + originalExpr.value,
                    cooked: ' ' + originalExpr.value,
                },
                true,
            ),
        ];
        return t.templateLiteral(quasis, [fontVarExpr]);
    } else {
        const quasis = [
            t.templateElement({ raw: '', cooked: '' }, false),
            t.templateElement({ raw: ' ', cooked: ' ' }, false),
            t.templateElement({ raw: '', cooked: '' }, true),
        ];
        return t.templateLiteral(quasis, [fontVarExpr, originalExpr]);
    }
}

/**
 * Removes font variables and classes from a className attribute
 * @param classNameAttr The className attribute to modify
 * @param options Configuration options for font removal
 * @returns true if the attribute was modified
 */
export function removeFontsFromClassName(
    classNameAttr: T.JSXAttribute,
    options: {
        fontIds?: string[];
        removeAll?: boolean;
    },
): boolean {
    if (!classNameAttr?.value) {
        return false;
    }

    try {
        if (t.isStringLiteral(classNameAttr.value)) {
            return removeFontFromStringLiteral(classNameAttr, options);
        }

        if (!t.isJSXExpressionContainer(classNameAttr.value)) {
            return false;
```

## Overview

File located at `packages/fonts/src/helpers/class-utils.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
