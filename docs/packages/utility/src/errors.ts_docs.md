# Documentation: errors.ts

## File Metadata
- **Path**: `packages/utility/src/errors.ts`
- **Type**: TypeScript
- **Size**: 4506 bytes
- **Lines**: 170

## Source Preview

```ts
import stripAnsi from 'strip-ansi';

export interface ParsedError {
    branchId: string;
    branchName: string;
    sourceId: string;
    type: 'frame' | 'terminal' | 'apply-code';
    content: string;
}

export function compareErrors(a: ParsedError, b: ParsedError): boolean {
    if (a.sourceId === b.sourceId && a.content === b.content) {
        return true;
    }
    return false;
}

export function shouldIgnoreMessage(message: string) {
    if (message.startsWith('<w>')) {
        return true;
    }
    return false;
}

export function isErrorMessage(data: string) {
    // Critical CLI errors
    const errorPatterns = [
        // Next.js errors
        'Syntax Error',
        'Reference Error',
        'Type Error',

        'command not found',
        'ENOENT:',
        'fatal:',
        'error:',

        // Critical Node.js errors
        'TypeError',
        'ReferenceError',
        'SyntaxError',
        'Cannot find module',
        'Module not found',

        // Critical React/Next.js errors
        'Failed to compile',
        'Build failed',
        'Invalid hook call',
        'Invalid configuration',
        'Parsing ecmascript source code failed',

        // Critical Package errors
        'npm ERR!',
        'yarn error',
        'pnpm ERR!',
        'Missing dependencies',

        // Critical TypeScript errors
        'TS2304:', // Cannot find name
        'TS2307:', // Cannot find module
    ];

    let errorFound = false;
    if (errorPatterns.some((pattern) => data.toLowerCase().includes(pattern.toLowerCase()))) {
        errorFound = true;
    }
    return errorFound;
}

export function isSuccessMessage(data: string): boolean {
    // Strict regex patterns for Next.js success scenarios
    const successRegexPatterns = [
        // Next.js dev server ready patterns
        /Local:\s+http:\/\/localhost:\d+/i,
        /Ready in \d+(\.\d+)?(ms|s)/i,
        /Compiled successfully in \d+(\.\d+)?(ms|s)/i,

        // HTTP method success responses for any route
        /(GET|POST|PUT|DELETE|PATCH|HEAD|OPTIONS)\s+\/[^\s]*\s+(200|201|204|304)/i,

        // Next.js build success patterns
        /Build completed in \d+(\.\d+)?(ms|s)/i,
        /Export completed/i,
        /Static generation complete/i,

        // Webpack compilation success
        /webpack compiled with \d+ warnings?/i,
        /webpack compiled successfully/i,
    ];

    // Strict string patterns that must match exactly
    const exactPatterns = [
        'compiled successfully',
        'ready - started server on',
        'event - compiled successfully',
    ];

    // Check regex patterns
    if (successRegexPatterns.some((regex) => regex.test(data))) {
        return true;
```

## Overview

File located at `packages/utility/src/errors.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
