# Documentation: design-mockup.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/landing-page/design-mockup/design-mockup.tsx`
- **Type**: TypeScript
- **Size**: 14829 bytes
- **Lines**: 313

## Source Preview

```tsx
import React from 'react';
import { DesignMockupIcons } from './design-mockup-icons';
import { vujahdayScript } from '../../../fonts';

// Image Card Component
interface ImageCardProps {
  src: string;
  alt: string;
  caption: string;
  isSelected?: boolean;
  lightMode?: boolean;
}

function ImageCard({ src, alt, caption, isSelected = false, lightMode = false }: ImageCardProps) {
  return (
    <div className={`break-inside-avoid mb-2 ${isSelected ? 'border-1 border-purple-500' : ''}`}>
      <div className="relative w-full">
        <div className={`${lightMode ? 'bg-gray-200' : 'bg-gray-800'} rounded-xs mb-1 absolute inset-0`}></div>
        <img 
          src={src}
          alt={alt}
          className="w-full mb-1.5 object-cover relative z-10"
          onError={(e) => {
            e.currentTarget.style.display = 'none';
          }}
        />
      </div>
      <p className={`text-[6px] ${lightMode ? 'text-gray-600' : 'text-gray-300'} leading-relaxed font-mono uppercase mb-3`}>{caption}</p>
    </div>
  );
}

export function DesignMockup() {
  return (
    <div className="bg-gray-800 w-140 h-140 rounded-sm flex flex-col overflow-hidden">
      {/* Top Navigation Bar */}
      <div className="h-10 bg-gray-900 border-b border-[0.5px] border-gray-600/50 flex items-center px-2 py-1.5 gap-2">
        {/* Logo */}
        <div className="w-5 h-5 bg-black rounded flex items-center justify-center">
          <span className={`text-white mr-1.5 text-xs ${vujahdayScript.className}`}>V</span>
        </div>
        
        {/* Search Bar */}
        <div className="flex-1 flex items-center bg-gray-600/20 rounded-sm px-2 py-1">
          <span className="text-[8px] text-gray-200/50 font-mono tracking-tight">Brutalist lair decor</span>
          <div className="ml-auto flex items-center gap-1">
            <DesignMockupIcons.CrossL className="w-2.5 h-2.5 text-gray-400" />
          </div>
        </div>
        
        {/* Right Buttons */}
        <div className="flex items-center gap-2">
            <div className="w-5 h-5 rounded-full bg-black"></div>
        </div>
      </div>
      
      {/* Main Content */}
      <div className="flex-1 flex h-full">
        {/* Left Sidebar */}
        <div className="w-11 flex flex-col items-center py-4 h-full justify-between">
          <div className="flex flex-col items-center gap-4">
            <DesignMockupIcons.Explore className="w-4 h-4 text-gray-500" />
            <DesignMockupIcons.Home className="w-4 h-4 text-gray-500" />
            <DesignMockupIcons.Messages className="w-4 h-4 text-gray-500" />
            <DesignMockupIcons.Notifications className="w-4 h-4 text-gray-500" />
          </div>
          <div className="items-center justify-end h-12">
            <DesignMockupIcons.Gear className="w-4 h-4 text-gray-500" />
          </div>
          
        </div>
        
        {/* Image Grid */}
        <div className="flex-1 pt-3 pr-4">
          <div className="columns-4 gap-4">
            {/* Image Cards */}
            <ImageCard
              src="/assets/the___daniel_httpss.mj.run4iXjsEavMyQ_minimalist_interior_wit_310f6c88-ea16-448f-af55-16f51782132a_1.jpg"
              alt="Minimalist Interior with Dramatic Lighting"
              caption="Minimalist Interior with Dramatic Lighting"
              isSelected={true}
            />
            <ImageCard
              src="/assets/the___daniel_httpss.mj.run8EdjwNCSTns_black_leather_bar_stool_013dbd70-a2cc-44f7-a314-bbe275b86563_3.jpg"
              alt="Black Leather Bar Stool"
              caption="Black Leather Bar Stool with Brass Accents"
            />
            <ImageCard
              src="/assets/the___daniel_httpss.mj.runzX8_66H3mvo_spikey_ceramic_iron_met_4e9c30d0-e0cd-4f56-87f7-f62c2f691c08_2.jpg"
              alt="Spikey Ceramic Iron Metal"
              caption="Spikey Ceramic Iron Metal Sculpture"
            />
            <ImageCard
              src="/assets/the___daniel_httpss.mj.runAp9BRoSUG-Q_silhouette_of_a_black_b_66ef6127-e9fd-4a70-8769-989d81178b23_1.jpg"
              alt="Black Bar Stool Silhouette"
              caption="Black Bar Stool Silhouette Design"
            />
            <ImageCard
              src="/assets/the___daniel_httpss.mj.runcW6Xiv8NRPs_close-up_of_two_ceramic_de5b83cb-7ee5-4430-af5b-f868d487ebe4_2.jpg"
              alt="Ceramic Brutalist Objects"
```

## Overview

File located at `apps/web/client/src/app/_components/landing-page/design-mockup/design-mockup.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
