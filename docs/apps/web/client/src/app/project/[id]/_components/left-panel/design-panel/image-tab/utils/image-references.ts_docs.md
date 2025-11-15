# image-references.ts

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/image-tab/utils/image-references.ts`
- **Extension**: .ts
- **Size**: 5,703 characters, 448 words, 142 lines
- **Language**: typescript

## Original Source

```typescript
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
            }
        },
    });

    if (!hasChanges) {
        return content;
    }

    return await getContentFromAst(ast, content);
}

/**
 * Replace image paths in a string (used for className updates)
 * Handles both full paths and filenames, avoiding double replacement
 */
function replaceImageInString(
    str: string,
    oldPath: string,
    newPath: string,
    oldFilename: string,
    newFilename: string
): string {
    let result = str;

    // Replace full path first if it exists
    if (result.includes(oldPath)) {
        result = result.replace(new RegExp(escapeRegExp(oldPath), 'g'), newPath);
    } else if (result.includes(oldFilename)) {
        // Only replace filename if full path wasn't found (to avoid double replacement)
        result = result.replace(new RegExp(escapeRegExp(oldFilename), 'g'), newFilename);
    }

    return result;
}

/**
 * Escape special regex characters in a string
 */
function escapeRegExp(str: string): string {
    return str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
}

```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/image-tab/utils/image-references.ts` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `updateImageReferences`
- `replaceImageInString`
- `escapeRegExp`

### Dependencies/Imports

- `@onlook/parser`
- `path`

## Usage Examples

See the source code above for implementation details.

## Performance & Security Notes

- Review this file for any security-sensitive operations
- Check for proper input validation and error handling
- Ensure no hardcoded credentials or secrets

## Related Files

This file may interact with other files in the repository. See folder documentation for context.

## Tests

Check for corresponding test files in test directories.

---
*Documentation generated by Repo Book Generator v1.0.0*
