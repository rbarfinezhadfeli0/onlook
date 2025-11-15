# Documentation: class-utils.test.ts

## File Metadata
- **Path**: `packages/fonts/test/class-utils.test.ts`
- **Type**: TypeScript
- **Size**: 10787 bytes
- **Lines**: 312

## Source Preview

```ts
import { describe, expect, test } from 'bun:test';
import fs from 'fs';
import path from 'path';
import { generate, parse, t, T } from '@onlook/parser';
import {
    updateJSXExpressionClassNameWithFont,
    updateStringLiteralClassNameWithFont,
    createTemplateLiteralWithFont,
    removeFontsFromClassName,
    createStringLiteralWithFont,
    updateTemplateLiteralWithFontClass,
} from '../src';
import { runDataDrivenTests } from './test-utils';

const __dirname = import.meta.dir;

async function processClassNameAttribute(
    inputContent: string,
    processor: (
        classNameAttr: T.JSXAttribute,
        fontVarExpr?: T.MemberExpression,
        fontName?: string,
    ) => boolean | void,
    fontName = 'inter',
): Promise<string> {
    const ast = parse(inputContent, {
        sourceType: 'module',
        plugins: ['typescript', 'jsx'],
    });

    const fontVarExpr = t.memberExpression(t.identifier(fontName), t.identifier('variable'));

    // Find the first JSX element with a className attribute
    let classNameAttr: T.JSXAttribute | null = null;

    const findClassNameAttr = (node: any) => {
        if (t.isJSXElement(node)) {
            const attr = node.openingElement.attributes.find(
                (attr: any) => t.isJSXAttribute(attr) && attr.name?.name === 'className',
            ) as T.JSXAttribute | undefined;
            if (attr && !classNameAttr) {
                classNameAttr = attr;
            }
        }
    };

    // Traverse the AST to find className attributes
    const traverse = (node: any) => {
        if (node && typeof node === 'object') {
            findClassNameAttr(node);
            for (const key in node) {
                if (Array.isArray(node[key])) {
                    node[key].forEach(traverse);
                } else if (typeof node[key] === 'object') {
                    traverse(node[key]);
                }
            }
        }
    };

    traverse(ast);

    if (classNameAttr) {
        const shouldSkipCodeGeneration = processor(classNameAttr, fontVarExpr, fontName);
        if (shouldSkipCodeGeneration) {
            return inputContent;
        }
    }

    const { code } = generate(ast);
    return code;
}

async function processTestCase(
    inputContent: string,
    functionName: 'updateStringLiteralClassNameWithFont' | 'updateJSXExpressionClassNameWithFont',
    fontName = 'inter',
): Promise<string> {
    return processClassNameAttribute(
        inputContent,
        (classNameAttr, fontVarExpr, fontName) => {
            if (functionName === 'updateStringLiteralClassNameWithFont') {
                updateStringLiteralClassNameWithFont(classNameAttr, fontVarExpr!);
            } else {
                updateJSXExpressionClassNameWithFont(classNameAttr, fontVarExpr!, fontName!);
            }
        },
        fontName,
    );
}

async function processRemoveFontsTestCase(
    inputContent: string,
    options: {
        fontIds?: string[];
        removeAll?: boolean;
    },
): Promise<string> {
    return processClassNameAttribute(inputContent, (classNameAttr) => {
        removeFontsFromClassName(classNameAttr, options);
```

## Overview

File located at `packages/fonts/test/class-utils.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
