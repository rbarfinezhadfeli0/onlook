# Documentation: layout.ts

## File Metadata
- **Path**: `packages/parser/src/code-edit/layout.ts`
- **Type**: TypeScript
- **Size**: 10149 bytes
- **Lines**: 308

## Source Preview

```ts
import { DEPRECATED_PRELOAD_SCRIPT_SRCS, ONLOOK_PRELOAD_SCRIPT_SRC } from '@onlook/constants';

import type { T } from '../packages';
import { t, traverse } from '../packages';

export const injectPreloadScript = (ast: T.File): T.File => {
    const hasScriptImport = isScriptImported(ast);
    if (!hasScriptImport) addScriptImport(ast);

    const { scriptCount, deprecatedScriptCount, injectedCorrectly } = scanForPreloadScript(ast);

    if (scriptCount === 1 && deprecatedScriptCount === 0 && injectedCorrectly) {
        return ast;
    }

    removeDeprecatedPreloadScripts(ast);

    let scriptInjected = false;
    let htmlFound = false;

    traverse(ast, {
        JSXElement(path) {
            const name = path.node.openingElement.name;
            if (!t.isJSXIdentifier(name)) return;

            if (name.name === 'html') {
                htmlFound = true;
                normalizeSelfClosingTag(path.node);
            }

            if (name.name === 'body') {
                normalizeSelfClosingTag(path.node);
                if (!scriptInjected) {
                    addScriptToJSXElement(path.node);
                    scriptInjected = true;
                }
            }
        },
    });

    if (!scriptInjected && htmlFound) {
        traverse(ast, {
            JSXElement(path) {
                if (t.isJSXIdentifier(path.node.openingElement.name, { name: 'html' })) {
                    createBodyTag(path.node);
                    scriptInjected = true;
                    path.stop();
                }
            },
        });
    }

    if (!scriptInjected && !htmlFound) {
        wrapWithHtmlAndBody(ast);
    }

    return ast;
};

function normalizeSelfClosingTag(node: T.JSXElement): void {
    if (node.openingElement.selfClosing) {
        node.openingElement.selfClosing = false;

        if (t.isJSXIdentifier(node.openingElement.name)) {
            node.closingElement = t.jsxClosingElement(
                t.jsxIdentifier(node.openingElement.name.name),
            );
        } else {
            node.closingElement = t.jsxClosingElement(node.openingElement.name);
        }

        node.children = [];
    }
}

function isScriptImported(ast: T.File): boolean {
    let found = false;
    traverse(ast, {
        ImportDeclaration(path) {
            if (
                t.isStringLiteral(path.node.source, { value: 'next/script' }) &&
                path.node.specifiers.some(
                    (s) =>
                        t.isImportDefaultSpecifier(s) &&
                        t.isIdentifier(s.local, { name: 'Script' }),
                )
            ) {
                found = true;
                path.stop();
            }
        },
    });
    return found;
}

function addScriptImport(ast: T.File): void {
    const scriptImport = t.importDeclaration(
        [t.importDefaultSpecifier(t.identifier('Script'))],
        t.stringLiteral('next/script'),
    );
```

## Overview

File located at `packages/parser/src/code-edit/layout.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
