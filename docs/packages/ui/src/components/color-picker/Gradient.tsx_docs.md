# Documentation: Gradient.tsx

## File Metadata
- **Path**: `packages/ui/src/components/color-picker/Gradient.tsx`
- **Type**: TypeScript
- **Size**: 42204 bytes
- **Lines**: 1012

## Source Preview

```tsx
import React, { useState, useCallback, useRef, useEffect } from 'react';
import { Color } from '@onlook/utility';
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '../select';
import { Tooltip, TooltipContent, TooltipTrigger } from '../tooltip';
import { Popover, PopoverContent, PopoverTrigger } from '../popover';
import { Icons } from '../icons';
import { ColorPicker } from './ColorPicker';

const FlipIcon = ({ className, ...props }: { className?: string; [key: string]: any }) => (
    <svg
        width="16"
        height="16"
        viewBox="0 0 15 16"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
        className={className}
        {...props}
    >
        <path
            d="M4.53409 13.4688L2.47603 11.4107C2.23195 11.1666 2.23195 10.7709 2.47603 10.5268L4.53409 8.46875"
            stroke="currentColor"
            strokeWidth="0.9375"
            strokeLinecap="round"
            strokeLinejoin="round"
        />
        <path
            d="M10.4688 7.53125L12.5268 5.47319C12.7709 5.22911 12.7709 4.83339 12.5268 4.58931L10.4688 2.53125"
            stroke="currentColor"
            strokeWidth="0.9375"
            strokeLinecap="round"
            strokeLinejoin="round"
        />
        <path
            d="M3.125 10.9688H12.6562"
            stroke="currentColor"
            strokeWidth="0.9375"
            strokeLinecap="round"
            strokeLinejoin="round"
        />
        <path
            d="M2.34375 5.03125H12.0312"
            stroke="currentColor"
            strokeWidth="0.9375"
            strokeLinecap="round"
            strokeLinejoin="round"
        />
    </svg>
);

const SelectedStopIcon = ({ className, ...props }: { className?: string; [key: string]: any }) => (
    <svg
        width="20"
        height="24"
        viewBox="0 0 26 32"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
        className={className}
        {...props}
    >
        <path
            d="M8 0.5H18C22.1421 0.5 25.5 3.85786 25.5 8V19.3242C25.5 22.7348 22.7348 25.5 19.3242 25.5C18.9905 25.5001 18.6689 25.6251 18.4229 25.8506L13 30.8213L7.57715 25.8506C7.33114 25.6251 7.00948 25.5001 6.67578 25.5C3.26519 25.5 0.5 22.7348 0.5 19.3242V8C0.5 3.85786 3.85786 0.5 8 0.5Z"
            fill="white"
            stroke="white"
        />
    </svg>
);

const UnselectedStopIcon = ({
    className,
    ...props
}: {
    className?: string;
    [key: string]: any;
}) => (
    <svg
        width="20"
        height="24"
        viewBox="0 0 26 32"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
        className={className}
        {...props}
    >
        <path
            d="M8 0.5H18C22.1421 0.5 25.5 3.85786 25.5 8V19.3242C25.5 22.7348 22.7348 25.5 19.3242 25.5C18.9905 25.5001 18.6689 25.6251 18.4229 25.8506L13 30.8213L7.57715 25.8506C7.33114 25.6251 7.00948 25.5001 6.67578 25.5C3.26519 25.5 0.5 22.7348 0.5 19.3242V8C0.5 3.85786 3.85786 0.5 8 0.5Z"
            fill="#444444"
            stroke="#666666"
        />
    </svg>
);

export interface GradientStop {
    id: string;
    color: string;
    position: number;
    opacity?: number; // Optional opacity property (0-100), defaults to 100
}

export interface GradientState {
    type: 'linear' | 'radial' | 'conic' | 'angular' | 'diamond';
```

## Overview

File located at `packages/ui/src/components/color-picker/Gradient.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
