# path.ts

## File Metadata
- **Type**: Text file
- **Path**: `packages/utility/src/path.ts`
- **Extension**: .ts
- **Size**: 4,702 characters, 508 words, 130 lines
- **Language**: typescript

## Original Source

```typescript
import { NEXT_JS_FILE_EXTENSIONS } from '@onlook/constants';
import { RouterType } from '@onlook/models';
import isSubdir from 'is-subdir';
import path from 'path';

// Utility to normalize paths for comparison (handles Windows and POSIX)
function normalize(p: string): string {
    if (typeof p !== 'string' || !p) return '';
    let np = p.replace(/\\/g, '/');
    // Lowercase drive letter for Windows
    if (typeof np === 'string' && np.length > 0 && /^[A-Za-z]:\//.test(np)) {
        np = np[0]?.toLowerCase() + np.slice(1);
    }
    return np;
}

// See: https://www.npmjs.com/package/is-subdir
// isSubdir(parentDir, subdir) returns true if subdir is the same as or inside parentDir
export function isSubdirectory(filePath: string, directories: string[]): boolean {
    const absFilePath = path.resolve(filePath);
    const normFilePath = normalize(absFilePath);
    for (const directory of directories) {
        const absDirectory = path.resolve(directory);
        const normDirectory = normalize(absDirectory);
        // Standard is-subdir check
        if (isSubdir(normDirectory, normFilePath)) {
            return true;
        }
        // If directory is a simple name (like 'foo' or '.git'), check if filePath contains it as a segment
        if (
            !directory.includes(path.sep) &&
            !directory.includes('/') &&
            !directory.includes('\\')
        ) {
            const segments = normFilePath.split('/');
            if (segments.includes(directory)) {
                return true;
            }
        }
        // Enhanced: handle mixed absolute/relative by checking if directory segments appear in file path
        const dirSegments = normalize(directory).split('/').filter(Boolean);
        const fileSegments = normFilePath.split('/').filter(Boolean);
        if (dirSegments.length > 0 && fileSegments.length >= dirSegments.length) {
            for (let i = 0; i <= fileSegments.length - dirSegments.length; i++) {
                let match = true;
                for (let j = 0; j < dirSegments.length; j++) {
                    if (fileSegments[i + j] !== dirSegments[j]) {
                        match = false;
                        break;
                    }
                }
                if (match) {
                    return true;
                }
            }
        }
    }
    return false;
}

// Utility to check if a file matches the conditions
export const isTargetFile = (
    targetFile: string,
    conditions: { fileName: string; targetExtensions: string[]; potentialPaths: string[] },
): boolean => {
    const { fileName, targetExtensions, potentialPaths } = conditions;

    const fileExtWithDot = path.extname(targetFile);
    if (!fileExtWithDot) {
        return false;
    }

    const hasValidExtension = targetExtensions.some((ext) =>
        ext.startsWith('.') ? ext === fileExtWithDot : ext === fileExtWithDot.slice(1),
    );

    if (!hasValidExtension) {
        return false;
    }

    const baseName = path.basename(targetFile, fileExtWithDot);
    if (baseName !== fileName) {
        return false;
    }

    const dirName = normalize(path.dirname(targetFile));
    return potentialPaths.some((p) => normalize(p) === dirName);
};

export const isRootLayoutFile = (
    filePath: string,
    routerType: RouterType = RouterType.APP,
): boolean => {
    const potentialPaths =
        routerType === RouterType.APP ? ['app', 'src/app'] : ['pages', 'src/pages'];
    return isTargetFile(filePath, {
        fileName: 'layout',
        targetExtensions: NEXT_JS_FILE_EXTENSIONS,
        potentialPaths,
    });
};

/**
 * Compare two file paths for equality, handling different formats robustly
 * Normalizes both paths before comparison to handle leading slashes, double slashes, etc.
 * 
 * Examples:
 * - pathsEqual('/src/app/page.tsx', 'src/app/page.tsx') => true
 * - pathsEqual('src//app/page.tsx', 'src/app/page.tsx') => true  
 * - pathsEqual('./src/app/page.tsx', 'src/app/page.tsx') => true
 */
export function pathsEqual(path1: string | undefined | null, path2: string | undefined | null): boolean {
    if (!path1 || !path2) return false;
    
    const normalizeForComparison = (p: string) => {
        const clean = p.startsWith('/') ? p.substring(1) : p;
        return path.posix.normalize(clean);
    };
    
    return normalizeForComparison(path1) === normalizeForComparison(path2);
}

export function pathMatchesAny(targetPath: string, paths: string[]): boolean {
    return paths.some(p => pathsEqual(targetPath, p));
}

export function findMatchingPath(targetPath: string, paths: string[]): string | undefined {
    return paths.find(p => pathsEqual(targetPath, p));
}

```

## High-Level Overview

This file is located at `packages/utility/src/path.ts` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `normalize`
- `isSubdirectory`
- `pathsEqual`
- `normalizeForComparison`
- `pathMatchesAny`
- `findMatchingPath`

### Dependencies/Imports

- `@onlook/constants`
- `@onlook/models`
- `is-subdir`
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
