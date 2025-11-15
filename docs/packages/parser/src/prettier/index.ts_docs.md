# Documentation: index.ts

## File Metadata
- **Path**: `packages/parser/src/prettier/index.ts`
- **Type**: TypeScript
- **Size**: 929 bytes
- **Lines**: 25

## Source Preview

```ts
import { NEXT_JS_FILE_EXTENSIONS } from "@onlook/constants";
import path from 'path';
import parserEstree from 'prettier/plugins/estree';
import parserTypescript from 'prettier/plugins/typescript';
import prettier from 'prettier/standalone';

export async function formatContent(filePath: string, content: string): Promise<string> {
    try {
        const extension = path.extname(filePath);
        if (!NEXT_JS_FILE_EXTENSIONS.includes(extension)) {
            console.log('Skipping formatting for unsupported file extension:', filePath);
            return content;
        }

        const formattedContent = await prettier.format(content, {
            filepath: filePath,
            plugins: [parserEstree, parserTypescript],
            parser: 'typescript',
        });
        return formattedContent;
    } catch (error: any) {
        console.error('Error formatting file:', error);
        return content;
    }
}
```

## Overview

File located at `packages/parser/src/prettier/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
