# Documentation: validators.test.ts

## File Metadata
- **Path**: `packages/fonts/test/validators.test.ts`
- **Type**: TypeScript
- **Size**: 6745 bytes
- **Lines**: 172

## Source Preview

```ts
import { describe, test, expect } from 'bun:test';
import { parse, traverse, t, T, NodePath } from '@onlook/parser';
import {
    isTailwindThemeProperty,
    hasPropertyName,
    isValidLocalFontDeclaration,
    hasLocalFontImport,
    findFontExportDeclaration,
    validateGoogleFontSetup,
} from '../src/helpers/validators';

// Helper to get NodePath for a property
function getObjectPropertyPath(ast: T.File, key: string): NodePath<T.ObjectProperty> | null {
    let foundPath: NodePath<T.ObjectProperty> | null = null;
    traverse(ast, {
        ObjectProperty(path) {
            if (t.isIdentifier(path.node.key) && path.node.key.name === key) {
                foundPath = path;
                path.stop();
            }
        },
    });
    return foundPath;
}

describe('isTailwindThemeProperty', () => {
    test('returns true for theme property in object', () => {
        const ast = parse('const config = { theme: {} }');
        const path = getObjectPropertyPath(ast, 'theme');
        expect(path).not.toBeNull();
        if (path) expect(isTailwindThemeProperty(path)).toBe(true);
    });
    test('returns false for non-theme property', () => {
        const ast = parse('const config = { fontFamily: {} }');
        const path = getObjectPropertyPath(ast, 'fontFamily');
        expect(path).not.toBeNull();
        if (path) expect(isTailwindThemeProperty(path)).toBe(false);
    });
});

describe('hasPropertyName', () => {
    test('returns true for matching property name', () => {
        const ast = parse('const obj = { src: "foo" }');
        const path = getObjectPropertyPath(ast, 'src');
        expect(path).not.toBeNull();
        if (path && path.node) expect(hasPropertyName(path.node, 'src')).toBe(true);
    });
    test('returns false for non-matching property name', () => {
        const ast = parse('const obj = { variable: "bar" }');
        const path = getObjectPropertyPath(ast, 'variable');
        expect(path).not.toBeNull();
        if (path && path.node) expect(hasPropertyName(path.node, 'src')).toBe(false);
    });
});

describe('isValidLocalFontDeclaration', () => {
    test('returns true for valid localFont declaration', () => {
        const ast = parse('const myFont = localFont({ src: "foo.woff2" })');
        const declStmt = ast.program.body[0];
        if (t.isVariableDeclaration(declStmt)) {
            const decl = declStmt.declarations[0];
            expect(isValidLocalFontDeclaration(decl, 'myFont')).toBe(true);
        }
    });
    test('returns false for wrong variable name', () => {
        const ast = parse('const otherFont = localFont({ src: "foo.woff2" })');
        const declStmt = ast.program.body[0];
        if (t.isVariableDeclaration(declStmt)) {
            const decl = declStmt.declarations[0];
            expect(isValidLocalFontDeclaration(decl, 'myFont')).toBe(false);
        }
    });
    test('returns false for non-localFont call', () => {
        const ast = parse('const myFont = notLocalFont({ src: "foo.woff2" })');
        const declStmt = ast.program.body[0];
        if (t.isVariableDeclaration(declStmt)) {
            const decl = declStmt.declarations[0];
            expect(isValidLocalFontDeclaration(decl, 'myFont')).toBe(false);
        }
    });
    test('returns false for missing object config', () => {
        const ast = parse('const myFont = localFont()');
        const declStmt = ast.program.body[0];
        if (t.isVariableDeclaration(declStmt)) {
            const decl = declStmt.declarations[0];
            expect(isValidLocalFontDeclaration(decl, 'myFont')).toBe(false);
        }
    });
});

describe('hasLocalFontImport', () => {
    test('returns true if import exists', () => {
        const ast = parse("import localFont from 'next/font/local';", { sourceType: 'module' });
        expect(hasLocalFontImport(ast)).toBe(true);
    });
    test('returns false if import does not exist', () => {
        const ast = parse("import { Inter } from 'next/font/google';", { sourceType: 'module' });
        expect(hasLocalFontImport(ast)).toBe(false);
    });
});
```

## Overview

File located at `packages/fonts/test/validators.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
