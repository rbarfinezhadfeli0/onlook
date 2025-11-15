# Documentation: font-config.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/font/font-config.ts`
- **Type**: TypeScript
- **Size**: 9011 bytes
- **Lines**: 284

## Source Preview

```ts
import {
    addGoogleFontSpecifier,
    generateFontVariableExport,
    migrateFontsFromLayout,
    parseFontDeclarations,
    removeFontDeclaration,
    validateGoogleFontSetup,
} from '@onlook/fonts';
import type { CodeDiff, Font } from '@onlook/models';
import { RouterType } from '@onlook/models';
import type { T } from '@onlook/parser';
import { generate, getAstFromContent, t } from '@onlook/parser';
import { camelCase } from 'lodash';
import type { EditorEngine } from '../engine';
import { normalizePath } from '../sandbox/helpers';

export const scanFontConfig = async (fontConfigPath: string, editorEngine: EditorEngine): Promise<Font[]> => {
    try {
        const file = await readFontConfigFile(fontConfigPath, editorEngine);
        if (!file) {
            return [];
        }

        const fonts = parseFontDeclarations(file.content);
        return fonts;
    } catch (error) {
        console.error('Error scanning fonts:', error);
        return [];
    }
}

/**
 * Scan existing fonts declaration in the layout file and move them to the font config file
 */
export const scanExistingFonts = async (layoutPath: string, editorEngine: EditorEngine): Promise<Font[] | undefined> => {
    const sandbox = editorEngine.activeSandbox;
    if (!sandbox) {
        console.error('No sandbox session found');
        return;
    }

    const normalizedLayoutPath = normalizePath(layoutPath);

    try {
        const file = await sandbox.readFile(normalizedLayoutPath);
        if (typeof file !== 'string') {
            console.log(`Layout file is not text: ${layoutPath}`);
            return [];
        }

        const result = migrateFontsFromLayout(file);

        if (result.fonts.length > 0) {
            await sandbox.writeFile(normalizedLayoutPath, result.layoutContent);
        }
        return result.fonts;
    } catch (error) {
        console.error('Error scanning existing fonts:', error);
        return [];
    }
}

/**
 * Adds a new font to the font configuration file
 */
export const addFontToConfig = async (font: Font, fontConfigPath: string, editorEngine: EditorEngine): Promise<boolean> => {
    try {
        // Convert the font family to the import name format (Pascal case, no spaces)
        const importName = font.family.replace(/\s+/g, '_');
        const fontName = camelCase(font.id);

        await ensureFontConfigFileExists(fontConfigPath, editorEngine);

        const fontConfig = await readFontConfigFile(fontConfigPath, editorEngine);
        if (!fontConfig) {
            console.error('Failed to read font config file');
            return false;
        }

        const { ast, content } = fontConfig;

        // Check if the font already exists in the font config file
        const { hasGoogleFontImport, hasImportName, hasFontExport } = validateGoogleFontSetup(
            content,
            importName,
            fontName,
        );

        if (hasFontExport) {
            console.log(`Font ${fontName} already exists in font.ts`);
            return false;
        }

        // Add the font declaration to the font config file
        const exportDeclaration: T.ExportNamedDeclaration = generateFontVariableExport(font);
        ast.program.body.push(exportDeclaration);

        // Add or update the import if needed
        if (!hasGoogleFontImport) {
            const importDeclaration = t.importDeclaration(
```

## Overview

File located at `apps/web/client/src/components/store/editor/font/font-config.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
