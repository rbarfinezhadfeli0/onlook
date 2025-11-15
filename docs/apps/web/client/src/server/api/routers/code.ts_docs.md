# Documentation: code.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/code.ts`
- **Type**: TypeScript
- **Size**: 8325 bytes
- **Lines**: 197

## Source Preview

```ts
import { env } from '@/env';
import FirecrawlApp from '@mendable/firecrawl-js';
import { applyCodeChange } from '@onlook/ai';
import type { WebSearchResult } from '@onlook/models';
import Exa from 'exa-js';
import { z } from 'zod';
import { createTRPCRouter, protectedProcedure } from '../trpc';

export const utilsRouter = createTRPCRouter({
    applyDiff: protectedProcedure
        .input(z.object({
            originalCode: z.string(),
            updateSnippet: z.string(),
            instruction: z.string(),
            metadata: z.object({
                projectId: z.string().optional(),
                conversationId: z.string().optional(),
            }).optional(),
        }))
        .mutation(async ({ input, ctx }): Promise<{ result: string | null, error: string | null }> => {
            try {
                const user = ctx.user;
                const metadata = {
                    ...input.metadata,
                    userId: user.id,
                };
                const result = await applyCodeChange(input.originalCode, input.updateSnippet, input.instruction, metadata);
                if (!result) {
                    throw new Error('Failed to apply code change. Please try again.');
                }
                return {
                    result,
                    error: null,
                };
            } catch (error) {
                console.error('Failed to apply code change', error);
                return {
                    error: error instanceof Error ? error.message : 'Unknown error',
                    result: null,
                };
            }
        }),
    scrapeUrl: protectedProcedure
        .input(z.object({
            url: z.string().url(),
            formats: z.array(z.enum(['markdown', 'html', 'json', 'branding'])).default(['markdown']),
            onlyMainContent: z.boolean().default(true),
            includeTags: z.array(z.string()).optional(),
            excludeTags: z.array(z.string()).optional(),
            waitFor: z.number().min(0).optional(),
        }))
        .mutation(async ({ input }): Promise<{ result: string | null, error: string | null }> => {
            try {
                if (!env.FIRECRAWL_API_KEY) {
                    throw new Error('FIRECRAWL_API_KEY is not configured');
                }

                const app = new FirecrawlApp({ apiKey: env.FIRECRAWL_API_KEY });

                // Cast formats to SDK type - 'branding' is supported by API but not in SDK types yet
                const result = await app.scrapeUrl(input.url, {
                    formats: input.formats as any,
                    onlyMainContent: input.onlyMainContent,
                    ...(input.includeTags && { includeTags: input.includeTags }),
                    ...(input.excludeTags && { excludeTags: input.excludeTags }),
                    ...(input.waitFor !== undefined && { waitFor: input.waitFor }),
                });

                if (!result.success) {
                    throw new Error(`Failed to scrape URL: ${result.error || 'Unknown error'}`);
                }

                const hasBranding = input.formats.includes('branding');
                const hasContentFormats = input.formats.some(f => ['markdown', 'html', 'json'].includes(f));

                // Extract branding data if requested - access via type assertion since SDK types may not include it yet
                const resultWithBranding = result as { branding?: unknown };
                const brandingData = hasBranding && resultWithBranding.branding
                    ? JSON.stringify(resultWithBranding.branding, null, 2)
                    : null;

                // Return the primary content format (markdown by default)
                // or the first available format if markdown isn't available
                const content = result.markdown ?? result.html ?? JSON.stringify(result.json, null, 2);

                // Combine content and branding if both are requested
                if (hasBranding && hasContentFormats) {
                    // Ensure at least one format is available
                    if (!content && !brandingData) {
                        throw new Error('No content or branding data was extracted from the URL');
                    }
                    
                    const parts: string[] = [];
                    if (content) {
                        parts.push(content);
                    }
                    if (brandingData) {
                        // Only add separator if we have both content and branding
                        if (content) {
                            parts.push('\n\n=== Brand Identity ===\n');
```

## Overview

File located at `apps/web/client/src/server/api/routers/code.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
