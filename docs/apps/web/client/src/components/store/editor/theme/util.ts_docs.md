# Documentation: util.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/theme/util.ts`
- **Type**: TypeScript
- **Size**: 18616 bytes
- **Lines**: 504

## Source Preview

```ts
import type { Root, Rule } from 'postcss';
import postcss from 'postcss';

import type { T } from '@onlook/parser';
import { DEFAULT_COLOR_NAME } from '@onlook/constants';
import { SystemTheme } from '@onlook/models/assets';
import { generate, getAstFromContent, parse, traverse } from '@onlook/parser';
import { parseHslValue } from '@onlook/utility';

export function addTailwindNestedColor(
    colorObj: T.ObjectExpression,
    parentName: string,
    newName: string,
    newCssVarName: string,
) {
    const parentColorObj = colorObj.properties.find((prop): prop is T.ObjectProperty =>
        isValidTailwindConfigProperty(prop, parentName),
    );

    if (parentColorObj) {
        if (parentColorObj.value.type === 'StringLiteral') {
            const oldValue = parentColorObj.value.value;
            parentColorObj.value = {
                type: 'ObjectExpression',
                properties: [
                    {
                        type: 'ObjectProperty',
                        key: {
                            type: 'Identifier',
                            name: DEFAULT_COLOR_NAME,
                        },
                        value: {
                            type: 'StringLiteral',
                            value: oldValue,
                        },
                        computed: false,
                        shorthand: false,
                    },
                    {
                        type: 'ObjectProperty',
                        key: {
                            type: 'Identifier',
                            name: newName,
                        },
                        value: {
                            type: 'StringLiteral',
                            value: `var(--${newCssVarName})`,
                        },
                        computed: false,
                        shorthand: false,
                    },
                ],
            };
        } else if (parentColorObj.value.type === 'ObjectExpression') {
            parentColorObj.value.properties.push({
                type: 'ObjectProperty',
                key: {
                    type: 'Identifier',
                    name: newName,
                },
                value: {
                    type: 'StringLiteral',
                    value: `var(--${newCssVarName})`,
                },
                computed: false,
                shorthand: false,
            });
        }
    }
}

// Helper to process CSS with PostCSS
async function processCss(css: string, plugins: any[]) {
    const result = await postcss(plugins).process(css, {
        from: undefined, // Prevents source map generation
    });
    return result.css;
}

export async function addTailwindCssVariable(
    cssContent: string,
    varName: string,
    color: string,
): Promise<string> {
    return processCss(cssContent, [
        {
            postcssPlugin: 'add-css-var',
            Once(root: Root) {
                root.walkRules(':root', (rule: Rule) => {
                    rule.append({ prop: `--${varName}`, value: color });
                });

                root.walkRules('.dark', (rule: Rule) => {
                    rule.append({ prop: `--${varName}`, value: color });
                });
            },
        },
    ]);
}
```

## Overview

File located at `apps/web/client/src/components/store/editor/theme/util.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
