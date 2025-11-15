# Documentation: inject.test.ts

## File Metadata
- **Path**: `packages/growth/tests/inject.test.ts`
- **Type**: TypeScript
- **Size**: 14612 bytes
- **Lines**: 403

## Source Preview

```ts
import { FileOperations } from '@onlook/utility';
import { afterEach, beforeEach, describe, expect, test } from 'bun:test';
import fs from 'fs';
import path from 'path';
import {
    addBuiltWithScript,
    injectBuiltWithScript,
    removeBuiltWithScript,
    removeBuiltWithScriptFromLayout,
} from '../src';

const fileOps: FileOperations = {
    readFile: async (filePath: string) => {
        return fs.readFileSync(filePath, 'utf8');
    },
    writeFile: async (filePath: string, content: string) => {
        fs.writeFileSync(filePath, content, 'utf8');
        return true;
    },
    fileExists: async (filePath: string) => {
        return fs.existsSync(filePath);
    },
    delete: async (filePath: string) => {
        fs.unlinkSync(filePath);
        return true;
    },
    copy: async (source: string, destination: string) => {
        fs.copyFileSync(source, destination);
        return true;
    },
};

describe('Built with Onlook Script', () => {
    const tempDir = path.join(process.cwd(), 'temp-test-project');
    const appDir = path.join(tempDir, 'app');
    const publicDir = path.join(tempDir, 'public');
    const layoutPath = path.join(appDir, 'layout.tsx');
    const scriptPath = path.join(publicDir, 'builtwith.js');

    // Set up a temporary Next.js project structure
    beforeEach(() => {
        // Create directories
        fs.mkdirSync(tempDir, { recursive: true });
        fs.mkdirSync(appDir, { recursive: true });
        fs.mkdirSync(publicDir, { recursive: true });

        // Create a basic layout.tsx file
        const layoutContent = `export default function RootLayout({
    children
}: Readonly<{
    children: React.ReactNode;
}>) {
    return (<html lang="en">
        <body className={inter.className}>
            {children}
        </body>
    </html>
    );
}`;
        fs.writeFileSync(layoutPath, layoutContent, 'utf8');
    });

    // Clean up after each test
    afterEach(() => {
        fs.rmSync(tempDir, { recursive: true, force: true });
    });

    test('injectBuiltWithScript adds Script component to layout.tsx', async () => {
        // Inject the script
        const result = await injectBuiltWithScript(tempDir, fileOps);
        expect(result).toBe(true);

        // Read the modified layout file
        const layoutContent = fs.readFileSync(layoutPath, 'utf8');

        // Verify Script import was added
        expect(layoutContent).toContain('import Script from "next/script";');

        // Verify Script component was added
        expect(layoutContent).toContain(
            '<Script src=\"/builtwith.js\" strategy=\"afterInteractive\" />',
        );
    });

    test('addBuiltWithScript copies script to public folder', async () => {
        // Add the script
        const result = await addBuiltWithScript(tempDir, fileOps);
        expect(result).toBe(true);

        // Verify the script file exists
        expect(fs.existsSync(scriptPath)).toBe(true);

        // Verify the content of the script
        const scriptContent = fs.readFileSync(scriptPath, 'utf8');
        expect(scriptContent).toContain('class BuiltWithOnlook extends HTMLElement');
    });

    test('removeBuiltWithScriptFromLayout removes Script component from layout.tsx', async () => {
        // First inject the script
        await injectBuiltWithScript(tempDir, fileOps);
```

## Overview

File located at `packages/growth/tests/inject.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
