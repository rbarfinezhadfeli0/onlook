# Documentation: validators.ts

## File Metadata
- **Path**: `packages/fonts/src/helpers/validators.ts`
- **Type**: TypeScript
- **Size**: 6507 bytes
- **Lines**: 176

## Source Preview

```ts
import {
    getAstFromContent,
    t,
    traverse,
    type NodePath,
    type T,
} from '@onlook/parser';

/**
 * Validates if an AST object property represents a Tailwind CSS theme configuration.
 * Checks that the property key is 'theme' and it's within an object expression context,
 * which is typical for Tailwind config structure.
 *
 * @param path - The AST node path for the object property to validate
 * @returns true if the property is a theme property, false otherwise
 *
 */
export function isTailwindThemeProperty(path: NodePath<T.ObjectProperty>): boolean {
    return (
        t.isIdentifier(path.node.key) &&
        path.node.key.name === 'theme' &&
        path.parent.type === 'ObjectExpression'
    );
}

/**
 * Validates if an object property, method, or spread element has a specific key name.
 * Useful for finding specific properties like 'fontFamily', 'src', 'variable' in font configurations.
 *
 * @param prop - The AST property node to check (ObjectProperty, ObjectMethod, or SpreadElement)
 * @param key - The expected property name to match against
 * @returns true if the property has the specified key name, false otherwise
 *
 */
export function hasPropertyName(
    prop: T.ObjectMethod | T.ObjectProperty | T.SpreadElement,
    key: string,
): boolean {
    return t.isObjectProperty(prop) && t.isIdentifier(prop.key) && prop.key.name === key;
}

/**
 * Validates if a variable declarator represents a properly structured local font declaration.
 * Checks for correct variable name, localFont function call, and object configuration structure.
 * Ensures the declaration follows Next.js localFont patterns.
 * 
 * @param declarator - The variable declarator AST node to validate
 * @param fontName - The expected font variable name to match
 * @returns true if the declaration is a valid local font setup, false otherwise

 */
export function isValidLocalFontDeclaration(
    declarator: T.VariableDeclarator,
    fontName: string,
): boolean {
    return (
        t.isIdentifier(declarator.id) &&
        declarator.id.name === fontName &&
        !!declarator.init &&
        t.isCallExpression(declarator.init) &&
        t.isIdentifier(declarator.init.callee) &&
        declarator.init.callee.name === 'localFont' &&
        declarator.init.arguments.length > 0 &&
        t.isObjectExpression(declarator.init.arguments[0])
    );
}

/**
 * Checks if a Next.js local font import statement exists in the AST.
 * Scans through import declarations to find 'next/font/local' imports,
 * which are required for using localFont function.
 *
 * @param ast - The AST file to search for local font imports
 * @returns true if localFont import exists, false otherwise
 *
 */
export function hasLocalFontImport(ast: T.File): boolean {
    return ast.program.body.some((node) => {
        if (t.isImportDeclaration(node)) {
            return node.source.value === 'next/font/local';
        }
        return false;
    });
}

/**
 * Searches for an existing font export declaration by name and returns both existence status and the node.
 * Traverses export declarations to find matching font variable names,
 * useful for preventing duplicates and enabling font updates.
 * 
 * @param ast - The AST file to search through
 * @param fontName - The font variable name to search for
 * @returns Object containing existence boolean and the found export node (if any)

 */
export function findFontExportDeclaration(
    ast: T.File,
    fontName: string,
): { fontNameExists: boolean; existingFontNode: T.ExportNamedDeclaration | null } {
    let fontNameExists = false;
```

## Overview

File located at `packages/fonts/src/helpers/validators.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
