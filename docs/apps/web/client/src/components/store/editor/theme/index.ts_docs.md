# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/theme/index.ts`
- **Type**: TypeScript
- **Size**: 46905 bytes
- **Lines**: 1215

## Source Preview

```ts

import { DEFAULT_COLOR_NAME, TAILWIND_WEB_COLORS } from '@onlook/constants';
import type {
    ClassReplacement,
    ColorUpdate,
    ConfigUpdateResult,
    ParsedColors,
    ThemeColors,
    UpdateResult,
} from '@onlook/models/assets';
import { SystemTheme } from '@onlook/models/assets';
import type { CodeDiffRequest } from '@onlook/models/code';
import type { TailwindColor } from '@onlook/models/style';
import {
    generate,
    getAstFromContent,
    getNodeClasses,
    isColorsObjectProperty,
    isObjectExpression,
    transformAst,
    traverse
} from '@onlook/parser';
import { getOidFromJsxElement } from '@onlook/parser/src/code-edit/helpers';
import { Color } from '@onlook/utility';
import { camelCase } from 'lodash';
import { makeAutoObservable } from 'mobx';
import type { EditorEngine } from '../engine';
import {
    addTailwindCssVariable,
    addTailwindNestedColor,
    addTailwindRootColor,
    extractColorsFromTailwindConfig,
    extractTailwindCssVariables,
    isValidTailwindConfigProperty,
    modifyTailwindConfig,
    updateTailwindCssVariable,
} from './util';

interface ColorValue {
    value: string;
    line?: number;
}

export class ThemeManager {
    private brandColors: Record<string, TailwindColor[]> = {};
    private defaultColors: Record<string, TailwindColor[]> = {};
    private configPath: string | null = null;
    private cssPath: string | null = null;

    constructor(
        private editorEngine: EditorEngine,
    ) {
        makeAutoObservable(this);
    }

    async scanConfig() {
        try {
            const configResult = await this.scanTailwindConfig();

            if (!configResult) {
                return;
            }

            const { cssContent, configContent, cssPath, configPath } = configResult;

            this.cssPath = cssPath;
            this.configPath = configPath;

            const cssConfig = typeof cssContent === 'string' ? JSON.parse(cssContent) : cssContent;
            const config =
                typeof configContent === 'string' ? JSON.parse(configContent) : configContent;

            const lightModeColors: ThemeColors = cssConfig.root || {};
            const darkModeColors: ThemeColors = cssConfig.dark || {};
            const parsed: ParsedColors = {};
            const groups: Record<string, Set<string>> = {};

            const processConfigObject = (obj: any, prefix = '', parentKey = '') => {
                Object.entries(obj).forEach(([key, value]) => {
                    const fullKey = prefix ? `${prefix}-${key}` : key;
                    if (parentKey) {
                        if (!groups[parentKey]) {
                            groups[parentKey] = new Set();
                        }
                        groups[parentKey].add(fullKey);
                    }
                    if (
                        typeof value === 'object' &&
                        value !== null &&
                        !Array.isArray(value) &&
                        !('value' in value)
                    ) {
                        processConfigObject(value, prefix ? `${prefix}-${key}` : key, key);

                        if (DEFAULT_COLOR_NAME in value) {
                            const varName = extractVarName(value.DEFAULT as string);
                            if (varName) {
                                parsed[key] = {
                                    name: key,
                                    lightMode: lightModeColors[varName]?.value ?? '',
```

## Overview

File located at `apps/web/client/src/components/store/editor/theme/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
