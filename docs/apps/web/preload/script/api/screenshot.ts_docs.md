# Documentation: screenshot.ts

## File Metadata
- **Path**: `apps/web/preload/script/api/screenshot.ts`
- **Type**: TypeScript
- **Size**: 10120 bytes
- **Lines**: 274

## Source Preview

```ts
export async function captureScreenshot(): Promise<{
    mimeType: string;
    data: string;
}> {
    try {
        // Use viewport dimensions to reduce size
        const viewportWidth = window.innerWidth;
        const viewportHeight = window.innerHeight;

        // Create a canvas with viewport dimensions
        const canvas = document.createElement('canvas');
        const context = canvas.getContext('2d');
        if (!context) {
            throw new Error('Failed to get canvas context');
        }

        // Set canvas dimensions to viewport size
        canvas.width = viewportWidth;
        canvas.height = viewportHeight;

        // Try modern getDisplayMedia API first (if available in this context)
        if (navigator.mediaDevices && navigator.mediaDevices.getDisplayMedia) {
            try {
                const stream = await navigator.mediaDevices.getDisplayMedia({
                    video: {
                        width: viewportWidth,
                        height: viewportHeight
                    } as MediaTrackConstraints
                });

                const video = document.createElement('video');
                video.srcObject = stream;
                video.autoplay = true;
                video.muted = true;

                await new Promise<void>((resolve) => {
                    video.onloadedmetadata = () => {
                        video.play();
                        video.oncanplay = () => {
                            context.drawImage(video, 0, 0, viewportWidth, viewportHeight);
                            stream.getTracks().forEach(track => track.stop());
                            resolve();
                        };
                    };
                });

                // Convert canvas to base64 string with compression
                const base64 = await compressImage(canvas);
                console.log(`Screenshot captured - Size: ~${Math.round((base64.length * 0.75) / 1024)} KB`);
                return {
                    mimeType: 'image/jpeg',
                    data: base64,
                };
            } catch (displayError) {
                console.log('getDisplayMedia failed, falling back to DOM rendering:', displayError);
            }
        }

        // Fallback: DOM-to-canvas rendering
        await renderDomToCanvas(context, viewportWidth, viewportHeight);

        // Convert canvas to base64 string with compression
        const base64 = await compressImage(canvas);
        console.log(`DOM screenshot captured - Size: ~${Math.round((base64.length * 0.75) / 1024)} KB`);
        return {
            mimeType: 'image/jpeg',
            data: base64,
        };
    } catch (error) {
        console.error('Failed to capture screenshot:', error);

        // Ultimate fallback: create a minimal screenshot
        const canvas = document.createElement('canvas');
        const context = canvas.getContext('2d');
        if (context) {
            canvas.width = 400;
            canvas.height = 300;

            // White background
            context.fillStyle = '#ffffff';
            context.fillRect(0, 0, 400, 300);

            // Error message
            context.fillStyle = '#ff0000';
            context.font = '14px Arial, sans-serif';
            context.textAlign = 'center';
            context.fillText('Screenshot unavailable', 200, 150);

            return {
                mimeType: 'image/jpeg',
                data: canvas.toDataURL('image/jpeg', 0.8),
            };
        }

        throw error;
    }
}

async function compressImage(canvas: HTMLCanvasElement): Promise<string> {
    const MAX_FILE_SIZE = 5 * 1024 * 1024; // 5MB in bytes (base64 is ~1.33x larger)
```

## Overview

File located at `apps/web/preload/script/api/screenshot.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
