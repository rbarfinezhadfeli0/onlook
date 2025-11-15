# Documentation: template.test.ts

## File Metadata
- **Path**: `packages/parser/test/template.test.ts`
- **Type**: TypeScript
- **Size**: 8041 bytes
- **Lines**: 238

## Source Preview

```ts
import { NodePath } from '@babel/traverse';
import * as t from '@babel/types';
import { CoreElementType, DynamicType } from '@onlook/models';
import { describe, expect, test } from 'bun:test';
import { getAstFromContent } from 'src';
import { traverse } from 'src/packages';
import {
    createTemplateNodeMap,
    getCoreElementInfo,
    getDynamicTypeInfo,
    isNodeElementArray,
} from 'src/template-node/map';

describe('Template Tests', () => {
    describe('createTemplateNodeMap', () => {
        test('should create mapping for simple component', () => {
            const code = `
                function App() {
                    return <div data-oid="test-id">Hello</div>;
                }
            `;
            const ast = getAstFromContent(code);
            if (!ast) {
                throw new Error('Failed to get ast');
            }
            const mapping = createTemplateNodeMap({
                ast,
                filename: 'test.tsx',
                branchId: 'test-branch',
            });

            expect(mapping?.get('test-id')).toBeDefined();
            expect(mapping?.get('test-id')?.component).toBe('App');
            expect(mapping?.get('test-id')?.path).toBe('test.tsx');
        });

        test('should handle nested components', () => {
            const code = `
                function Child() {
                    return <div data-oid="child-id">Child</div>;
                }
                function Parent() {
                    return <div data-oid="parent-id"><Child /></div>;
                }
            `;
            const ast = getAstFromContent(code);
            if (!ast) {
                throw new Error('Failed to get ast');
            }
            const mapping = createTemplateNodeMap({
                ast,
                filename: 'test.tsx',
                branchId: 'test-branch',
            });

            expect(mapping?.get('child-id')?.component).toBe('Child');
            expect(mapping?.get('parent-id')?.component).toBe('Parent');
        });

        test('should handle dynamic array elements', () => {
            const code = `
                function List() {
                    return (
                        <div>
                            {items.map(item => (
                                <div data-oid="list-item">Item</div>
                            ))}
                        </div>
                    );
                }
            `;
            const ast = getAstFromContent(code);
            if (!ast) {
                throw new Error('Failed to get ast');
            }
            const mapping = createTemplateNodeMap({
                ast,
                filename: 'test.tsx',
                branchId: 'test-branch',
            });

            expect(mapping?.get('list-item')?.dynamicType).toBe(DynamicType.ARRAY);
        });

        test('should handle conditional elements', () => {
            const code = `
                function Conditional() {
                    return (
                        <div>
                            {condition ? <div data-oid="cond-id">True</div> : null}
                        </div>
                    );
                }
            `;
            const ast = getAstFromContent(code);
            if (!ast) {
                throw new Error('Failed to get ast');
            }
            const mapping = createTemplateNodeMap({
                ast,
```

## Overview

File located at `packages/parser/test/template.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
