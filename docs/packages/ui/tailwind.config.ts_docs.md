# Documentation: tailwind.config.ts

## File Metadata
- **Path**: `packages/ui/tailwind.config.ts`
- **Type**: TypeScript
- **Size**: 11337 bytes
- **Lines**: 293

## Source Preview

```ts
import type { Config } from 'tailwindcss';
import { colors, fontSize } from './tokens';

const config = {
    darkMode: ['class', '[data-mode="dark"]'],
    content: ['./src/**/*.{ts,tsx}'],
    prefix: '',
    theme: {
        container: {
            center: true,
            padding: '2rem',
            screens: {
                '2xl': '1400px',
            },
        },
        extend: {
            colors: {
                ...colors,
                background: {
                    DEFAULT: 'hsl(var(--background))',
                    onlook: 'hsl(var(--background-onlook))',
                    brand: {
                        DEFAULT: 'hsl(var(--background-brand))',
                        secondary: 'hsl(var(--background-brand-secondary))',
                    },
                    primary: 'hsl(var(--background-primary))',
                    secondary: 'hsl(var(--background-secondary))',
                    positive: 'hsl(var(--background-positive))',
                    tertiary: 'hsl(var(--background-tertiary))',
                    'toolbar-base': 'hsl(var(--background-toolbar-base))',
                    hover: 'hsl(var(--background-hover))',
                    active: 'hsl(var(--background-active))',
                },
                foreground: {
                    DEFAULT: 'hsl(var(--foreground))',
                    onlook: 'hsl(var(--foreground-onlook))',
                    brand: 'hsl(var(--foreground-brand))',
                    primary: 'hsl(var(--foreground-primary))',
                    secondary: 'hsl(var(--foreground-secondary))',
                    tertiary: 'hsl(var(--foreground-tertiary))',
                    quadranary: 'hsl(var(--foreground-quadranary))',
                    positive: 'hsl(var(--foreground-positive))',
                    hover: 'hsl(var(--foreground-hover))',
                    active: 'hsl(var(--foreground-active))',
                    disabled: 'hsl(var(--foreground-disabled))',
                },
                primary: {
                    DEFAULT: 'hsl(var(--primary))',
                    foreground: 'hsl(var(--primary-foreground))',
                },
                secondary: {
                    DEFAULT: 'hsl(var(--secondary))',
                    foreground: 'hsl(var(--secondary-foreground))',
                },
                destructive: {
                    DEFAULT: 'hsl(var(--destructive))',
                    foreground: 'hsl(var(--destructive-foreground))',
                },
                card: {
                    DEFAULT: 'hsl(var(--card))',
                    foreground: 'hsl(var(--card-foreground))',
                },
                popover: {
                    DEFAULT: 'hsl(var(--popover))',
                    foreground: 'hsl(var(--popover-foreground))',
                },
                icon: {
                    DEFAULT: 'hsl(var(--icon))',
                    active: 'hsl(var(--icon-active))',
                    hover: 'hsl(var(--icon-hover))',
                    disabled: 'hsl(var(--icon-disabled))',
                },
                border: {
                    DEFAULT: 'hsl(var(--border))',
                    active: 'hsl(var(--border-active))',
                    hover: 'hsl(var(--border-hover))',
                },
                muted: {
                    DEFAULT: 'hsl(var(--muted))',
                    foreground: 'hsl(var(--muted-foreground))',
                },
                accent: {
                    DEFAULT: 'hsl(var(--accent))',
                    foreground: 'hsl(var(--accent-foreground))',
                },
                np: {
                    primary: {
                        card: {
                            background: {
                                DEFAULT: 'var(--np-primary-card-background)',
                                hover: 'var(--np-primary-card-background-hover)',
                            },
                            border: {
                                DEFAULT: 'var(--np-primary-card-border)',
                                hover: 'var(--np-primary-card-border-hover)',
                            },
                            text: 'var(--np-primary-card-text)',
                            subtext: 'var(--np-primary-card-subtext)',
                        },
                        icon: {
```

## Overview

File located at `packages/ui/tailwind.config.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
