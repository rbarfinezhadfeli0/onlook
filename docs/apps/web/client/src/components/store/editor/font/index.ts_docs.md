# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/font/index.ts`
- **Type**: TypeScript
- **Size**: 13099 bytes
- **Lines**: 405

## Source Preview

```ts
'use client';

import { type CodeDiff, type FontUploadFile } from '@onlook/models';
import type { Font } from '@onlook/models/assets';
import { generate } from '@onlook/parser';
import { makeAutoObservable } from 'mobx';
import type { EditorEngine } from '../engine';
import { addFontToConfig, ensureFontConfigFileExists, getFontConfigPath, readFontConfigFile, removeFontFromConfig, scanExistingFonts, scanFontConfig } from './font-config';
import { FontSearchManager } from './font-search-manager';
import { uploadFonts } from './font-upload-manager';
import { addFontVariableToRootLayout, clearDefaultFontFromRootLayout, getCurrentDefaultFont, removeFontVariableFromRootLayout, updateDefaultFontInRootLayout, } from './layout-manager';
import {
    addFontToTailwindConfig,
    ensureTailwindConfigExists,
    removeFontFromTailwindConfig,
} from './tailwind-config';

export class FontManager {
    private _fonts: Font[] = [];
    private _fontFamilies: Font[] = [];
    private _defaultFont: string | null = null;
    private _isScanning = false;
    private _isUploading = false;
    private previousFonts: Font[] = [];

    // Managers
    private fontSearchManager: FontSearchManager;

    constructor(private editorEngine: EditorEngine) {
        makeAutoObservable(this);

        // Initialize managers
        this.fontSearchManager = new FontSearchManager();
    }

    init() {
        this.loadInitialFonts();
        this.getCurrentDefaultFont();
        this.syncFontsWithConfigs();
    }

    private async loadInitialFonts(): Promise<void> {
        await this.fontSearchManager.loadInitialFonts();
    }

    async scanFonts(): Promise<Font[]> {
        this._isScanning = true;
        try {
            // Scan existing fonts and move them to config
            const existedFonts = await this.scanExistingFonts();
            if (existedFonts && existedFonts.length > 0) {
                await this.addFonts(existedFonts);
            }

            const fontConfigPath = await getFontConfigPath(this.editorEngine);
            if (!fontConfigPath) {
                console.error('No font config path found');
                return [];
            }
            // Scan fonts from config file
            const fonts = await scanFontConfig(fontConfigPath, this.editorEngine);
            this._fonts = fonts;

            // Update font search manager with current fonts
            this.fontSearchManager.updateFontsList(this._fonts);

            return fonts;
        } catch (error) {
            console.error('Error scanning fonts:', error);
            return [];
        } finally {
            this._isScanning = false;
        }
    }

    /**
     * Scan existing fonts declaration in the layout file and move them to the font config file
     */
    private async scanExistingFonts(): Promise<Font[] | undefined> {
        try {
            const layoutPath = await this.editorEngine.activeSandbox.getLayoutPath();
            if (!layoutPath) {
                console.log('Could not get layout path');
                return [];
            }

            return await scanExistingFonts(layoutPath, this.editorEngine);
        } catch (error) {
            console.error('Error scanning existing fonts:', error);
            return [];
        }
    }

    /**
     * Adds a new font to the project
     */
    async addFont(font: Font): Promise<boolean> {
        try {
            const fontConfigPath = await getFontConfigPath(this.editorEngine);
            if (!fontConfigPath) {
```

## Overview

File located at `apps/web/client/src/components/store/editor/font/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
