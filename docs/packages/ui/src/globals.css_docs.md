# Documentation: globals.css

## File Metadata
- **Path**: `packages/ui/src/globals.css`
- **Type**: CSS
- **Size**: 19823 bytes
- **Lines**: 570

## Source Preview

```css
@import 'tailwindcss';
@source "../../../node_modules/streamdown/dist/index.js";

@custom-variant dark (&:is(.dark *));
@plugin '@tailwindcss/typography';
@config '../tailwind.config.ts';

@theme {
    /* Container configuration */
    --container-padding: 2rem;
    --container-2xl: 1400px;

    /* Animation configurations */
    --animate-accordion-down: accordion-down 0.2s ease-out;
    --animate-accordion-up: accordion-up 0.2s ease-out;
    --animate-edit-panel-in: edit-panel-in 1s ease;
    --animate-layer-panel-in: layer-panel-in 1s ease;
    --animate-toolbar-up: toolbar-up 1.25s ease;
    --animate-wiggle: wiggle 0.5s cubic-bezier(0.25, 1, 0.5, 1) 7s infinite;
    --animate-shine: shine var(--duration) infinite linear;

    /* Keyframe definitions */
    @keyframes accordion-down {
        from {
            height: 0;
        }
        to {
            height: var(--radix-accordion-content-height);
        }
    }

    @keyframes accordion-up {
        from {
            height: var(--radix-accordion-content-height);
        }
        to {
            height: 0;
        }
    }

    @keyframes layer-panel-in {
        from {
            transform: translateX(-100%);
        }
        to {
            transform: translateX(0);
        }
    }

    @keyframes edit-panel-in {
        from {
            transform: translateX(15rem);
        }
        to {
            transform: translateX(0);
        }
    }

    @keyframes toolbar-up {
        0% {
            transform: translateY(150%) translateX(-50%);
        }
        50% {
            transform: translateY(150%) translateX(-50%);
        }
        100% {
            transform: translateY(0) translateX(-50%);
        }
    }

    @keyframes wiggle {
        0% {
            transform: rotate(0.5deg);
        }
        33% {
            transform: rotate(-0.5deg);
        }
        66% {
            transform: rotate(0.5deg);
        }
        100% {
            transform: rotate(-0.5deg);
        }
    }

    @keyframes shine {
        0% {
            background-position: 0% 0%;
        }
        50% {
            background-position: 100% 100%;
        }
        100% {
            background-position: 0% 0%;
        }
    }

    /* Font size tokens */
    --font-size-title1: 2.25rem;
    --font-leading-title1: auto;
```

## Overview

File located at `packages/ui/src/globals.css` in the Onlook repository.

---
**Generated**: 2025-11-15
