# Documentation: messages.test.ts

## File Metadata
- **Path**: `apps/web/client/test/messages.test.ts`
- **Type**: TypeScript
- **Size**: 10459 bytes
- **Lines**: 285

## Source Preview

```ts
import { describe, expect, test } from 'bun:test';
import { readdir } from 'fs/promises';
import path from 'path';

// Path to locales directory
const LOCALES_DIR = path.join(import.meta.dir, '../messages');

// Helper function to get all translation files
async function getTranslationFiles() {
    const locales = await readdir(LOCALES_DIR);
    const translationFiles: { locale: string; path: string }[] = [];

    for (const locale of locales) {
        const localePath = path.join(LOCALES_DIR, locale);
        const stats = await Bun.file(localePath).stat();

        if (stats.isFile() && locale.endsWith('.json')) {
            translationFiles.push({ locale: locale.replace('.json', ''), path: localePath });
        }
    }

    return translationFiles;
}

// Helper function to read and parse a JSON file
async function readJsonFile(filePath: string) {
    const file = Bun.file(filePath);
    const content = await file.text();
    return JSON.parse(content);
}

// Helper function to get all keys from an object (recursively)
function getAllKeys(obj: any, prefix = ''): string[] {
    let keys: string[] = [];

    for (const key in obj) {
        const newPrefix = prefix ? `${prefix}.${key}` : key;

        if (typeof obj[key] === 'object' && obj[key] !== null && !Array.isArray(obj[key])) {
            // Recursively get keys for nested objects
            keys = [...keys, ...getAllKeys(obj[key], newPrefix)];
        } else {
            keys.push(newPrefix);
        }
    }

    return keys;
}

// Helper function to check if a key exists in an object
function hasKey(obj: any, keyPath: string): boolean {
    const parts = keyPath.split('.');
    let current = obj;

    for (const part of parts) {
        if (current === undefined || current === null || typeof current !== 'object') {
            return false;
        }

        current = current[part];
    }

    return current !== undefined;
}

// Helper function to get value at a specific key path
function getValueAtPath(obj: any, keyPath: string): any {
    const parts = keyPath.split('.');
    let current = obj;

    for (const part of parts) {
        if (current === undefined || current === null || typeof current !== 'object') {
            return undefined;
        }

        current = current[part];
    }

    return current;
}

describe('Localization Files', () => {
    test('all locales should have translation files', async () => {
        const translationFiles = await getTranslationFiles();
        expect(translationFiles.length).toBeGreaterThan(0);

        // Log the found locales for debugging
        console.log('Found locales:', translationFiles.map((f) => f.locale).join(', '));
    });

    test('all translation files should have the same keys', async () => {
        const translationFiles = await getTranslationFiles();
        expect(translationFiles.length).toBeGreaterThan(0);

        // Use English as the reference
        const referenceLocale = translationFiles.find((f) => f.locale === 'en');
        expect(referenceLocale).toBeDefined();

        if (!referenceLocale) {
            throw new Error('Reference locale (en) not found');
```

## Overview

File located at `apps/web/client/test/messages.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
