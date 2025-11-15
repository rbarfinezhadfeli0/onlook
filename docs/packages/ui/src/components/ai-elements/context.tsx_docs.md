# Documentation: context.tsx

## File Metadata
- **Path**: `packages/ui/src/components/ai-elements/context.tsx`
- **Type**: TypeScript
- **Size**: 11070 bytes
- **Lines**: 366

## Source Preview

```tsx
'use client';

import type { LanguageModelUsage } from 'ai';
import { type ComponentProps, createContext, useContext } from 'react';
import { estimateCost } from 'tokenlens';
import { Button } from '../../components/button';
import { HoverCard, HoverCardContent, HoverCardTrigger } from '../../components/hover-card';
import { Progress } from '../../components/progress';
import { cn } from '../../utils';

const PERCENT_MAX = 100;
const clamp01 = (v: number) => Math.min(1, Math.max(0, v));
const pct = (used: number, max: number) => (max > 0 ? clamp01(used / max) : 0);
const ICON_RADIUS = 10;
const ICON_VIEWBOX = 24;
const ICON_CENTER = 12;
const ICON_STROKE_WIDTH = 2;

type ContextSchema = {
    usedTokens: number;
    maxTokens: number;
    usage?: LanguageModelUsage;
    modelId?: string;
};

const ContextContext = createContext<ContextSchema | null>(null);

const useContextValue = () => {
    const context = useContext(ContextContext);

    if (!context) {
        throw new Error('Context components must be used within Context');
    }

    return context;
};

export type ContextProps = ComponentProps<typeof HoverCard> & ContextSchema;

export const Context = ({ usedTokens, maxTokens, usage, modelId, ...props }: ContextProps) => (
    <ContextContext.Provider
        value={{
            usedTokens,
            maxTokens,
            usage,
            modelId,
        }}
    >
        <HoverCard closeDelay={0} openDelay={0} {...props} />
    </ContextContext.Provider>
);

const ContextIcon = () => {
    const { usedTokens, maxTokens } = useContextValue();
    const circumference = 2 * Math.PI * ICON_RADIUS;
    const usedPercent = pct(usedTokens, maxTokens);
    const dashOffset = circumference * (1 - usedPercent);

    return (
        <svg
            aria-label="Model context usage"
            height="20"
            role="img"
            style={{ color: 'currentcolor' }}
            viewBox={`0 0 ${ICON_VIEWBOX} ${ICON_VIEWBOX}`}
            width="20"
        >
            <circle
                cx={ICON_CENTER}
                cy={ICON_CENTER}
                fill="none"
                opacity="0.25"
                r={ICON_RADIUS}
                stroke="currentColor"
                strokeWidth={ICON_STROKE_WIDTH}
            />
            <circle
                cx={ICON_CENTER}
                cy={ICON_CENTER}
                fill="none"
                opacity="0.7"
                r={ICON_RADIUS}
                stroke="currentColor"
                strokeDasharray={`${circumference} ${circumference}`}
                strokeDashoffset={dashOffset}
                strokeLinecap="round"
                strokeWidth={ICON_STROKE_WIDTH}
                style={{ transformOrigin: 'center', transform: 'rotate(-90deg)' }}
            />
        </svg>
    );
};

export type ContextTriggerProps = ComponentProps<typeof Button>;

export const ContextTrigger = ({ children, ...props }: ContextTriggerProps) => {
    const { usedTokens, maxTokens } = useContextValue();
    const usedPercent = pct(usedTokens, maxTokens);
    const renderedPercent = new Intl.NumberFormat('en-US', {
        style: 'percent',
```

## Overview

File located at `packages/ui/src/components/ai-elements/context.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
