# Documentation: tailwind-color-editor.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/shared/mockups/tailwind-color-editor.tsx`
- **Type**: TypeScript
- **Size**: 17214 bytes
- **Lines**: 266

## Source Preview

```tsx
'use client';

import React, { useState } from 'react';
import { Color } from '@onlook/utility';
import { ColorPicker } from '@onlook/ui/color-picker';
import { Icons } from '@onlook/ui/icons';
import { ColorSwatchGroup } from '../../landing-page/color-swatch-group';
import { ToolbarButton } from '@/app/project/[id]/_components/editor-bar/toolbar-button';
import { InputSeparator } from '@/app/project/[id]/_components/editor-bar/separator';
import { Icons as EditorIcons } from '@onlook/ui/icons';

export function TailwindColorEditorMockup() {
  const [color, setColor] = useState<Color>(() => Color.from('#0088FF').withAlpha(1));

  // Local aliases to satisfy JSX typing in this mock file
  const ImageIcon = Icons.Image as unknown as React.FC<React.SVGProps<SVGSVGElement>>;
  const CloseIcon = Icons.CrossS as unknown as React.FC<React.SVGProps<SVGSVGElement>>;

  const bunkerSwatches = [
    'bg-[#0D0F12]', 'bg-[#171A1F]', 'bg-[#1B1F26]', 'bg-[#20242C]', 'bg-[#252A33]', 'bg-[#2B303B]',
    'bg-[#313846]', 'bg-[#3A4354]', 'bg-[#424B5E]', 'bg-[#4B5566]', 'bg-[#515C70]'
  ];

  return (
    <div className="w-full h-100 bg-background-onlook/80 rounded-lg relative overflow-hidden">
      {/* Morphing shader preview bound to picker color, positioned to the right of the dropdown */}
      <div
        className="absolute top-24 left-[200px] z-10 w-[640px] h-[420px] rounded-[28px] border border-foreground-primary/10 overflow-hidden shadow-[0_30px_80px_-20px_rgba(0,0,0,0.45)]"
        style={{
          WebkitMaskImage: 'radial-gradient(140% 140% at 50% 50%, black 86%, transparent 100%)',
          maskImage: 'radial-gradient(140% 140% at 50% 50%, black 86%, transparent 100%)',
        }}
      >
        {/* Animated gooey blobs */}
        {(() => {
          const primary = color.toHex();
          const complementary = new Color({ ...color, h: (color.h + 0.5) % 1, a: 1 }).toHex();
          const triadic = new Color({ ...color, h: (color.h + 0.33) % 1, a: 1 }).toHex();
          const split1 = new Color({ ...color, h: (color.h + 0.42) % 1, a: 1 }).toHex();
          const split2 = new Color({ ...color, h: (color.h + 0.58) % 1, a: 1 }).toHex();
          const primaryLight = new Color({ ...color, v: Math.min(1, color.v * 1.12), a: 1 }).toHex();
          const primaryDark = new Color({ ...color, v: Math.max(0, color.v * 0.82), a: 1 }).toHex();
          // alpha-adjusted variants for the soft background field
          const primaryBg = `${primary}B3`; // ~70%
          const compBg = `${complementary}40`; // ~25%
          const triadicBg = `${triadic}33`; // ~20%
          return (
            <>
              <style>
                {`
                  @keyframes blobFloat1 { 0% { transform: translate(-10%, -10%) scale(1); } 33% { transform: translate(22%, -26%) scale(1.18); } 66% { transform: translate(10%, 12%) scale(0.98); } 100% { transform: translate(-10%, -10%) scale(1); } }
                  @keyframes blobFloat2 { 0% { transform: translate(40%, -5%) scale(1.08); } 33% { transform: translate(5%, 22%) scale(0.95); } 66% { transform: translate(30%, 15%) scale(1.18); } 100% { transform: translate(40%, -5%) scale(1.08); } }
                  @keyframes blobFloat3 { 0% { transform: translate(8%, 28%) scale(1.16); } 33% { transform: translate(-18%, 12%) scale(1.02); } 66% { transform: translate(0%, 22%) scale(1.12); } 100% { transform: translate(8%, 28%) scale(1.16); } }
                  @keyframes blobFloat4 { 0% { transform: translate(15%, -10%) scale(1); } 50% { transform: translate(5%, 8%) scale(1.2); } 100% { transform: translate(15%, -10%) scale(1); } }
                  @keyframes blobFloat5 { 0% { transform: translate(-10%, 10%) scale(1); } 50% { transform: translate(10%, -8%) scale(1.15); } 100% { transform: translate(-10%, 10%) scale(1); } }
                  @keyframes gradientShift { 0% { filter: hue-rotate(0deg); } 100% { filter: hue-rotate(360deg); } }
                  @keyframes waveSlide1 { 0% { transform: translateY(10%) translateX(-10%) rotate(-8deg); } 50% { transform: translateY(-4%) translateX(6%) rotate(-4deg); } 100% { transform: translateY(10%) translateX(-10%) rotate(-8deg); } }
                  @keyframes waveSlide2 { 0% { transform: translateY(-12%) translateX(8%) rotate(-6deg); } 50% { transform: translateY(6%) translateX(-4%) rotate(-10deg); } 100% { transform: translateY(-12%) translateX(8%) rotate(-6deg); } }
                  @keyframes waveSlide3 { 0% { transform: translateY(6%) translateX(2%) rotate(-12deg); } 50% { transform: translateY(-8%) translateX(-6%) rotate(-6deg); } 100% { transform: translateY(6%) translateX(2%) rotate(-12deg); } }
                `}
              </style>
              <div className="absolute inset-0 bg-black/10" />
              <div
                className="absolute -inset-40 blur-3xl opacity-90"
                style={{
                  background: `radial-gradient(40% 40% at 20% 30%, ${primaryBg} 0%, transparent 60%), radial-gradient(35% 35% at 75% 25%, ${compBg} 0%, transparent 60%), radial-gradient(45% 45% at 50% 80%, ${triadicBg} 0%, transparent 60%)`,
                  animation: 'gradientShift 60s linear infinite',
                }}
              />
              {/* Waves grouped under an extra blur to ensure no edges */}
              <div className="absolute inset-0" style={{ filter: 'blur(16px) saturate(110%)' }}>
                {/* Morphing wave ribbons (curved masks) */}
                <div
                  className="absolute inset-0 opacity-70"
                  style={{
                    background: `linear-gradient(90deg, ${primaryDark} 0%, ${primary} 68%, ${complementary} 100%)`,
                    filter: 'saturate(120%) blur(18px)',
                    WebkitMaskImage: 'radial-gradient(120% 100% at 50% 0%, transparent 30%, black 52% 66%, transparent 74%)',
                    maskImage: 'radial-gradient(120% 100% at 50% 0%, transparent 30%, black 52% 66%, transparent 74%)',
                    animation: 'waveSlide1 18s ease-in-out infinite',
                  }}
                />
                {/* highlight for wave 1 (softer edge, no visible border) */}
                <div
                  className="absolute inset-0 mix-blend-screen opacity-[0.14]"
                  style={{
                    background: 'linear-gradient(90deg, rgba(255,255,255,0.4), rgba(255,255,255,0))',
                    filter: 'blur(18px)',
                    WebkitMaskImage: 'radial-gradient(120% 100% at 50% 0%, transparent 36%, black 58% 62%, transparent 70%)',
                    maskImage: 'radial-gradient(120% 100% at 50% 0%, transparent 36%, black 58% 62%, transparent 70%)',
                    animation: 'waveSlide1 18s ease-in-out infinite',
                  }}
                />
                <div
                  className="absolute inset-0 opacity-60"
                  style={{
                    background: `linear-gradient(90deg, ${triadic} 0%, ${primaryLight} 72%, ${split1} 100%)`,
                    filter: 'saturate(130%) blur(18px)',
                    WebkitMaskImage: 'radial-gradient(140% 110% at 50% 100%, transparent 34%, black 56% 68%, transparent 80%)',
                    maskImage: 'radial-gradient(140% 110% at 50% 100%, transparent 34%, black 56% 68%, transparent 80%)',
```

## Overview

File located at `apps/web/client/src/app/_components/shared/mockups/tailwind-color-editor.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
