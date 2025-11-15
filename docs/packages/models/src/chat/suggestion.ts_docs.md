# Documentation: suggestion.ts

## File Metadata
- **Path**: `packages/models/src/chat/suggestion.ts`
- **Type**: TypeScript
- **Size**: 873 bytes
- **Lines**: 31

## Source Preview

```ts
import { z } from 'zod';

export interface ProjectSuggestions {
    id: string;
    projectId: string;
    suggestions: ChatSuggestion[];
}

export interface ChatSuggestion {
    title: string;
    prompt: string;
}

export const ChatSuggestionsSchema = z.object({
    suggestions: z
        .array(
            z.object({
                title: z
                    .string()
                    .describe(
                        'The display title of the suggestion. This will be shown to the user. Keep it concise but descriptive.',
                    ),
                prompt: z
                    .string()
                    .describe(
                        'The prompt for the suggestion. This will be used to generate the suggestion. Make this as detailed and specific as possible.',
                    ),
            }),
        )
        .length(3),
});
```

## Overview

File located at `packages/models/src/chat/suggestion.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
