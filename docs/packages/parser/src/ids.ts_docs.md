# Documentation: ids.ts

## File Metadata
- **Path**: `packages/parser/src/ids.ts`
- **Type**: TypeScript
- **Size**: 8257 bytes
- **Lines**: 267

## Source Preview

```ts
import { EditorAttributes } from '@onlook/constants';
import { createOid } from '@onlook/utility';

import { isReactFragment } from './helpers';
import type { T } from './packages';
import { t, traverse } from './packages';

/**
 * Generates a unique OID that doesn't conflict with global or local OIDs
 */
function generateUniqueOid(globalOids: Set<string>, localOids: Set<string>): string {
    let newOid: string;
    do {
        newOid = createOid();
    } while (globalOids.has(newOid) || localOids.has(newOid));
    return newOid;
}

/**
 * Creates a new JSX data-oid attribute with the given value
 */
function createOidAttribute(oidValue: string): T.JSXAttribute {
    return t.jSXAttribute(
        t.jSXIdentifier(EditorAttributes.DATA_ONLOOK_ID),
        t.stringLiteral(oidValue),
    );
}

/**
 * Removes all existing OID attributes from the element
 */
function removeAllOidAttributes(
    attributes: (T.JSXAttribute | T.JSXSpreadAttribute)[],
    indices: number[],
): void {
    // Remove in reverse order to maintain correct indices
    indices
        .sort((a, b) => b - a)
        .forEach((index) => {
            attributes.splice(index, 1);
        });
}

/**
 * Checks if an OID should be replaced due to branch or local conflicts
 */
function shouldReplaceOid(
    oidValue: string,
    globalOids: Set<string>,
    localOids: Set<string>,
    branchOidMap: Map<string, string>,
    currentBranchId?: string,
): boolean {
    const oidOwnerBranch = branchOidMap.get(oidValue);

    // Replace OID if:
    // 1. It exists globally AND belongs to a different branch, OR
    // 2. It's already used elsewhere in this same AST
    return (
        (globalOids.has(oidValue) && oidOwnerBranch && oidOwnerBranch !== currentBranchId) ||
        localOids.has(oidValue)
    );
}

/**
 * Handles elements that have multiple or invalid OIDs by removing all and creating a new one
 */
function handleProblematicOids(
    attributes: (T.JSXAttribute | T.JSXSpreadAttribute)[],
    oidIndices: number[],
    globalOids: Set<string>,
    localOids: Set<string>,
): string {
    // Remove all existing OID attributes
    removeAllOidAttributes(attributes, oidIndices);

    // Generate and add new unique OID
    const newOid = generateUniqueOid(globalOids, localOids);
    const newOidAttribute = createOidAttribute(newOid);
    attributes.push(newOidAttribute);
    localOids.add(newOid);

    return newOid;
}

/**
 * Handles elements with a single valid OID by checking for conflicts and replacing if necessary
 */
function handleSingleValidOid(
    attributes: (T.JSXAttribute | T.JSXSpreadAttribute)[],
    oidValue: string,
    oidIndex: number,
    globalOids: Set<string>,
    localOids: Set<string>,
    branchOidMap: Map<string, string>,
    currentBranchId?: string,
): { oidValue: string; wasReplaced: boolean } {
    if (shouldReplaceOid(oidValue, globalOids, localOids, branchOidMap, currentBranchId)) {
        // Generate new unique OID and replace the existing one
        const newOid = generateUniqueOid(globalOids, localOids);
```

## Overview

File located at `packages/parser/src/ids.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
