# Documentation: font.ts

## File Metadata
- **Path**: `packages/utility/src/font.ts`
- **Type**: TypeScript
- **Size**: 6075 bytes
- **Lines**: 206

## Source Preview

```ts
import { DEFAULT, VARIANTS } from '@onlook/fonts';
import { camelCase } from 'lodash';

/**
 * Extracts the actual font name from a font file name
 * Removes file extensions, weight/style indicators, and other common suffixes
 */

interface FontParts {
    family: string;
    weight: string;
    style: string;
}

function extractFontParts(fileName: string): FontParts {
    // Remove file extension
    let name = fileName.replace(/\.[^/.]+$/, '');

    // Define common font weight and style terms
    const weightTerms = [
        'extra light',
        'ultra light',
        'extra black',
        'ultra black',
        'extralight',
        'ultralight',
        'extra bold',
        'ultra bold',
        'extrablack',
        'ultrablack',
        'semi bold',
        'demi bold',
        'extrabold',
        'ultrabold',
        'hairline',
        'semibold',
        'demibold',
        'regular',
        'medium',
        'normal',
        'light',
        'black',
        'heavy',
        'thin',
        'bold',
        'book',
    ];

    const styleTerms = ['italic', 'oblique', 'slanted', 'kursiv'];

    let family = '';
    let weight = '';
    let style = '';

    // Special case: If the name contains spaces without hyphens or underscores, return as title case
    if (/\s/.test(name) && !/[-_]/.test(name)) {
        family = toTitleCase(name);
        return { family, weight: '', style: '' }; // Exit early for names with spaces but no delimiters
    }

    const parts = name.split(/[-_\s]+/);

    // Filter out weight terms, style terms, and numeric weights
    const filteredParts = parts.filter((part) => {
        const lowerPart = part.toLowerCase();
        // Check if part is a weight term or style term
        if (weightTerms.includes(lowerPart)) {
            weight = lowerPart;
            return false;
        }

        if (styleTerms.includes(lowerPart)) {
            style = lowerPart;
            return false;
        }

        // Check for combined terms like "BoldItalic"
        for (const weightTerm of weightTerms) {
            for (const styleTerm of styleTerms) {
                const combined = weightTerm + styleTerm;
                if (lowerPart === combined) {
                    weight = weightTerm;
                    style = styleTerm;
                    return false;
                }
            }
        }

        // Check for numeric weights (e.g., 100, 300, 700)
        if (/^\d+(?:wt|weight)?$/.test(part)) {
            weight = part.replace(/[^\d]/g, '');
            return false;
        }

        return true;
    });

    if (!family) {
        family = filteredParts.join(' ');
        family = family.replace(/([a-z])([A-Z])/g, '$1 $2');
```

## Overview

File located at `packages/utility/src/font.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
