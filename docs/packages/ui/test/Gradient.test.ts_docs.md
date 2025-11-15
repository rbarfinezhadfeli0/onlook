# Documentation: Gradient.test.ts

## File Metadata
- **Path**: `packages/ui/test/Gradient.test.ts`
- **Type**: TypeScript
- **Size**: 23611 bytes
- **Lines**: 588

## Source Preview

```ts
import { describe, expect, test } from 'bun:test';
import { parseGradientFromCSS, type GradientState } from '../src/components/color-picker/Gradient';

describe('parseGradientFromCSS', () => {
    describe('Linear Gradients', () => {
        test('should parse basic linear gradient with angle', () => {
            const css = 'linear-gradient(45deg, #ff0000 0%, #00ff00 100%)';
            const result = parseGradientFromCSS(css);

            expect(result).toEqual({
                type: 'linear',
                angle: 45,
                stops: [
                    { id: 'stop-1', color: '#FF0000', position: 0, opacity: 100 },
                    { id: 'stop-2', color: '#00FF00', position: 100, opacity: 100 },
                ],
            });
        });

        test('should parse linear gradient without angle', () => {
            const css = 'linear-gradient(#ff0000, #00ff00)';
            const result = parseGradientFromCSS(css);

            expect(result).toEqual({
                type: 'linear',
                angle: 90,
                stops: [
                    { id: 'stop-1', color: '#FF0000', position: 0, opacity: 100 },
                    { id: 'stop-2', color: '#00FF00', position: 100, opacity: 100 },
                ],
            });
        });

        test('should parse linear gradient with multiple stops', () => {
            const css = 'linear-gradient(90deg, #ff0000 0%, #ffff00 50%, #00ff00 100%)';
            const result = parseGradientFromCSS(css);

            expect(result).toEqual({
                type: 'linear',
                angle: 90,
                stops: [
                    { id: 'stop-1', color: '#FF0000', position: 0, opacity: 100 },
                    { id: 'stop-2', color: '#FFFF00', position: 50, opacity: 100 },
                    { id: 'stop-3', color: '#00FF00', position: 100, opacity: 100 },
                ],
            });
        });

        test('should parse linear gradient with RGB colors', () => {
            const css = 'linear-gradient(180deg, rgb(255, 0, 0) 0%, rgb(0, 255, 0) 100%)';
            const result = parseGradientFromCSS(css);

            expect(result).toEqual({
                type: 'linear',
                angle: 180,
                stops: [
                    { id: 'stop-1', color: '#FF0000', position: 0, opacity: 100 },
                    { id: 'stop-2', color: '#00FF00', position: 100, opacity: 100 },
                ],
            });
        });

        test('should parse linear gradient with RGBA colors', () => {
            const css =
                'linear-gradient(270deg, rgba(255, 0, 0, 0.5) 0%, rgba(0, 255, 0, 0.8) 100%)';
            const result = parseGradientFromCSS(css);

            expect(result).toEqual({
                type: 'linear',
                angle: 270,
                stops: [
                    { id: 'stop-1', color: '#FF0000', position: 0, opacity: 100 },
                    { id: 'stop-2', color: '#00FF00', position: 100, opacity: 100 },
                ],
            });
        });

        test('should parse linear gradient with HSL colors', () => {
            const css = 'linear-gradient(135deg, hsl(0, 100%, 50%) 0%, hsl(120, 100%, 50%) 100%)';
            const result = parseGradientFromCSS(css);

            expect(result).toEqual({
                type: 'linear',
                angle: 135,
                stops: [
                    { id: 'stop-1', color: '#FF0000', position: 0, opacity: 100 },
                    { id: 'stop-2', color: '#00FF00', position: 100, opacity: 100 },
                ],
            });
        });

        test('should parse linear gradient with named colors', () => {
            const css = 'linear-gradient(45deg, red 0%, blue 100%)';
            const result = parseGradientFromCSS(css);

            expect(result).toEqual({
                type: 'linear',
                angle: 45,
                stops: [
                    { id: 'stop-1', color: '#FF0000', position: 0, opacity: 100 },
```

## Overview

File located at `packages/ui/test/Gradient.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
