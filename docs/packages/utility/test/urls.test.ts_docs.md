# Documentation: urls.test.ts

## File Metadata
- **Path**: `packages/utility/test/urls.test.ts`
- **Type**: TypeScript
- **Size**: 8503 bytes
- **Lines**: 252

## Source Preview

```ts
import { describe, it, expect, beforeEach, afterEach } from 'bun:test';
import { inferPageFromUrl } from '../src/urls';

// Mock console.error to suppress expected error logs in tests
let originalConsoleError: typeof console.error;

describe('inferPageFromUrl', () => {
    beforeEach(() => {
        originalConsoleError = console.error;
    });

    afterEach(() => {
        console.error = originalConsoleError;
    });

    describe('Root path handling', () => {
        it('should return Home for root path', () => {
            expect(inferPageFromUrl('https://example.com/')).toEqual({
                name: 'Home',
                path: '/',
            });
        });

        it('should return Home for URL without trailing slash', () => {
            expect(inferPageFromUrl('https://example.com')).toEqual({
                name: 'Home',
                path: '/',
            });
        });

        it('should return Home for localhost root', () => {
            expect(inferPageFromUrl('http://localhost:3000/')).toEqual({
                name: 'Home',
                path: '/',
            });
        });
    });

    describe('Single path segment', () => {
        it('should extract page name from single segment', () => {
            expect(inferPageFromUrl('https://example.com/about')).toEqual({
                name: 'about',
                path: '/about',
            });
        });

        it('should handle dashes in page names', () => {
            expect(inferPageFromUrl('https://example.com/contact-us')).toEqual({
                name: 'contact us',
                path: '/contact-us',
            });
        });

        it('should handle underscores in page names', () => {
            expect(inferPageFromUrl('https://example.com/user_profile')).toEqual({
                name: 'user profile',
                path: '/user_profile',
            });
        });

        it('should handle mixed dashes and underscores', () => {
            expect(inferPageFromUrl('https://example.com/user-profile_settings')).toEqual({
                name: 'user profile settings',
                path: '/user-profile_settings',
            });
        });

        it('should handle multiple consecutive dashes/underscores', () => {
            expect(inferPageFromUrl('https://example.com/test--page__name')).toEqual({
                name: 'test  page  name',
                path: '/test--page__name',
            });
        });
    });

    describe('Multiple path segments', () => {
        it('should return the last segment as page name', () => {
            expect(inferPageFromUrl('https://example.com/blog/post-title')).toEqual({
                name: 'post title',
                path: '/blog/post-title',
            });
        });

        it('should handle deep nested paths', () => {
            expect(inferPageFromUrl('https://example.com/admin/users/edit')).toEqual({
                name: 'edit',
                path: '/admin/users/edit',
            });
        });

        it('should handle paths with multiple levels and formatting', () => {
            expect(inferPageFromUrl('https://example.com/api/v1/user-settings')).toEqual({
                name: 'user settings',
                path: '/api/v1/user-settings',
            });
        });
    });

    describe('URLs with query parameters and fragments', () => {
        it('should ignore query parameters', () => {
```

## Overview

File located at `packages/utility/test/urls.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
