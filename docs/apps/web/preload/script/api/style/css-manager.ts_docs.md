# Documentation: css-manager.ts

## File Metadata
- **Path**: `apps/web/preload/script/api/style/css-manager.ts`
- **Type**: TypeScript
- **Size**: 7489 bytes
- **Lines**: 220

## Source Preview

```ts
import { EditorAttributes } from '@onlook/constants';
import type { StyleChange } from '@onlook/models';
import { generate, parse, walk, type CssNode, type Declaration, type Raw, type Rule, type SelectorList } from 'css-tree';
import { getDomIdSelector } from '../../helpers';

class CSSManager {
    private static instance: CSSManager;
    private constructor() { }

    public injectDefaultStyles() {
        try {
            const styleElement = document.createElement('style');
            styleElement.id = EditorAttributes.ONLOOK_STYLESHEET_ID;
            styleElement.textContent = `
            [${EditorAttributes.DATA_ONLOOK_EDITING_TEXT}="true"] {
                opacity: 0;
            }
            nextjs-portal {
                display: none;
            }
        `;
            document.head.appendChild(styleElement);
        } catch (error) {
            console.warn('Error injecting default styles', error);
        }
    }

    public static getInstance(): CSSManager {
        if (!CSSManager.instance) {
            CSSManager.instance = new CSSManager();
        }
        return CSSManager.instance;
    }

    private get stylesheet(): CssNode {
        const styleElement: HTMLStyleElement = (document.getElementById(
            EditorAttributes.ONLOOK_STYLESHEET_ID,
        ) || this.createStylesheet()) as HTMLStyleElement;
        styleElement.textContent = styleElement.textContent || '';
        return parse(styleElement.textContent);
    }

    private set stylesheet(ast: CssNode) {
        const styleElement: HTMLStyleElement = (document.getElementById(
            EditorAttributes.ONLOOK_STYLESHEET_ID,
        ) || this.createStylesheet()) as HTMLStyleElement;
        styleElement.textContent = generate(ast);
    }

    private createStylesheet(): HTMLStyleElement {
        const styleElement = document.createElement('style');
        styleElement.id = EditorAttributes.ONLOOK_STYLESHEET_ID;
        document.head.appendChild(styleElement);
        return styleElement;
    }

    find(ast: CssNode, selectorToFind: string) {
        const matchingNodes: CssNode[] = [];
        walk(ast, {
            visit: 'Rule',
            enter: (node: CssNode) => {
                if (node.type === 'Rule') {
                    const rule = node as Rule;
                    if (rule.prelude.type === 'SelectorList') {
                        (rule.prelude as SelectorList).children.forEach((selector) => {
                            const selectorText = generate(selector);
                            if (selectorText === selectorToFind) {
                                matchingNodes.push(node);
                            }
                        });
                    }
                }
            },
        });
        return matchingNodes;
    }

    public updateStyle(domId: string, style: Record<string, StyleChange>) {
        const selector = getDomIdSelector(domId, false);
        const ast = this.stylesheet;
        for (const [property, value] of Object.entries(style)) {
            const cssProperty = this.jsToCssProperty(property);
            const matchingNodes = this.find(ast, selector);
            if (!matchingNodes.length) {
                this.addRule(ast, selector, cssProperty, value.value);
            } else {
                matchingNodes.forEach((node) => {
                    if (node.type === 'Rule') {
                        this.updateRule(node, cssProperty, value.value);
                    }
                });
            }
        }
        this.stylesheet = ast;
    }

    addRule(ast: CssNode, selector: string, property: string, value: string) {
        const newRule: Rule = {
            type: 'Rule',
            prelude: {
```

## Overview

File located at `apps/web/preload/script/api/style/css-manager.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
