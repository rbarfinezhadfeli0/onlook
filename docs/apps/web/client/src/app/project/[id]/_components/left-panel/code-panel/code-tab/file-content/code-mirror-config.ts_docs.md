# Documentation: code-mirror-config.ts

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/file-content/code-mirror-config.ts`
- **Type**: TypeScript
- **Size**: 14036 bytes
- **Lines**: 421

## Source Preview

```ts
import { autocompletion } from '@codemirror/autocomplete';
import { css } from '@codemirror/lang-css';
import { html } from '@codemirror/lang-html';
import { javascript } from '@codemirror/lang-javascript';
import { json } from '@codemirror/lang-json';
import { markdown } from '@codemirror/lang-markdown';
import { bracketMatching, HighlightStyle, syntaxHighlighting } from '@codemirror/language';
import { lintGutter } from '@codemirror/lint';
import { highlightSelectionMatches } from '@codemirror/search';
import { StateEffect, StateField } from '@codemirror/state';
import { Decoration, type DecorationSet, drawSelection, EditorView, highlightActiveLine, highlightActiveLineGutter, highlightSpecialChars, keymap, lineNumbers } from '@codemirror/view';
import { tags } from '@lezer/highlight';
import { debounce } from 'lodash';

// Custom colors for CodeMirror
const customColors = {
    orange: '#FFAC60',
    purple: '#C478FF',
    blue: '#3FA4FF',
    green: '#1AC69C',
    pink: '#FF32C6'
}

// Basic theme for CodeMirror
export const basicTheme = {
    '&': {
        fontSize: '13px',
        backgroundColor: 'transparent',
    },
    '&.cm-focused .cm-selectionBackground, & .cm-selectionBackground': {
        backgroundColor: 'rgba(21, 170, 147, 0.2) !important',
    },
    '.cm-content': {
        lineHeight: '1.5',
    },
};

//dark theme for code editor
export const customDarkTheme = EditorView.theme({
    '&': {
        color: '#ffffff',
        backgroundColor: '#000000',
        fontSize: '13px',
        userSelect: 'none !important',
    },
    '.cm-content': {
        padding: '10px 0',
        lineHeight: '1.5',
        caretColor: customColors.blue,
        backgroundColor: '#000000',
        userSelect: 'text !important',
    },
    '.cm-focused': {
        outline: 'none',
    },
    '&.cm-focused .cm-cursor': {
        borderLeftColor: customColors.blue,
        borderLeftWidth: '2px'
    },
    '&.cm-focused .cm-selectionBackground, ::selection': {
        backgroundColor: 'rgba(63, 164, 255, 0.2)',
    },
    '&.cm-editor.cm-focused .cm-selectionBackground': {
        backgroundColor: `${customColors.green}33 !important`,
    },
    '&.cm-editor .cm-selectionBackground': {
        backgroundColor: `${customColors.green}33 !important`,
    },
    '&.cm-editor .cm-content ::selection': {
        backgroundColor: `${customColors.green}33 !important`,
    },
    '.cm-line ::selection': {
        backgroundColor: `${customColors.green}33 !important`,
    },
    '::selection': {
        backgroundColor: `${customColors.green}33 !important`,
    },
    '.cm-selectionBackground': {
        backgroundColor: 'rgba(63, 164, 255, 0.2)',
    },
    '.cm-gutters': {
        backgroundColor: '#0a0a0a !important',
        color: '#6b7280 !important',
        border: 'none !important',
        borderRight: '1px solid #1f2937 !important',
        width: '45px !important'
    },
    ".cm-foldGutter": {
        width: '12px !important'
    },
    '.cm-gutterElement': {
        color: '#6b7280',
        width: '12px !important'
    },
    '.cm-lineNumbers .cm-gutterElement': {
        color: '#6b7280',
        fontSize: '12px'
    },
    '.cm-activeLine': {
        backgroundColor: 'rgba(255, 255, 255, 0.02)'
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/file-content/code-mirror-config.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
