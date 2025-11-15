# Documentation: image-references.ts

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/image-tab/utils/image-references.ts`
- **Type**: TypeScript
- **Size**: 5703 bytes
- **Lines**: 141

## Source Preview

```ts
import { getAstFromContent, getContentFromAst, t, traverse } from '@onlook/parser';
import path from 'path';

/**
 * Update all image references in a file from oldPath to newPath
 * Uses AST manipulation to update src attributes, className (including Tailwind), and style props
 */
export async function updateImageReferences(
    content: string,
    oldImagePath: string,
    newImagePath: string
): Promise<string> {
    const ast = getAstFromContent(content);
    if (!ast) {
        return content;
    }

    const oldFileName = path.basename(oldImagePath);
    const newFileName = path.basename(newImagePath);

    let hasChanges = false;

    traverse(ast, {
        JSXOpeningElement(nodePath) {
            const { node } = nodePath;

            for (const attr of node.attributes) {
                if (!t.isJSXAttribute(attr) || !t.isJSXIdentifier(attr.name)) {
                    continue;
                }

                const attrName = attr.name.name;

                // Update src attribute
                if (attrName === 'src' && t.isStringLiteral(attr.value)) {
                    const srcValue = attr.value.value;
                    if (srcValue.includes(oldImagePath)) {
                        attr.value.value = srcValue.replace(oldImagePath, newImagePath);
                        hasChanges = true;
                    } else if (srcValue.includes(oldFileName)) {
                        attr.value.value = srcValue.replace(oldFileName, newFileName);
                        hasChanges = true;
                    }
                }

                // Update className (handles Tailwind and other class-based images)
                if (attrName === 'className' && t.isStringLiteral(attr.value)) {
                    const className = attr.value.value;
                    // Check if contains image filename before processing
                    if (className.includes(oldFileName) || className.includes(oldImagePath)) {
                        const updated = replaceImageInString(className, oldImagePath, newImagePath, oldFileName, newFileName);
                        if (updated !== className) {
                            attr.value.value = updated;
                            hasChanges = true;
                        }
                    }
                }

                // Update className in template literals
                if (attrName === 'className' && t.isJSXExpressionContainer(attr.value)) {
                    const expression = attr.value.expression;
                    if (t.isTemplateLiteral(expression)) {
                        for (const quasi of expression.quasis) {
                            const rawValue = quasi.value.raw;
                            if (rawValue.includes(oldImagePath)) {
                                quasi.value.raw = rawValue.replace(oldImagePath, newImagePath);
                                quasi.value.cooked = quasi.value.raw;
                                hasChanges = true;
                            } else if (rawValue.includes(oldFileName)) {
                                quasi.value.raw = rawValue.replace(oldFileName, newFileName);
                                quasi.value.cooked = quasi.value.raw;
                                hasChanges = true;
                            }
                        }
                    }
                }

                // Update style prop backgroundImage
                if (attrName === 'style' && t.isJSXExpressionContainer(attr.value)) {
                    const expression = attr.value.expression;
                    if (t.isObjectExpression(expression)) {
                        for (const prop of expression.properties) {
                            if (
                                t.isObjectProperty(prop) &&
                                t.isIdentifier(prop.key) &&
                                prop.key.name === 'backgroundImage' &&
                                t.isStringLiteral(prop.value)
                            ) {
                                const bgValue = prop.value.value;
                                if (bgValue.includes(oldImagePath)) {
                                    prop.value.value = bgValue.replace(oldImagePath, newImagePath);
                                    hasChanges = true;
                                } else if (bgValue.includes(oldFileName)) {
                                    prop.value.value = bgValue.replace(oldFileName, newFileName);
                                    hasChanges = true;
                                }
                            }
                        }
                    }
                }
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/image-tab/utils/image-references.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
