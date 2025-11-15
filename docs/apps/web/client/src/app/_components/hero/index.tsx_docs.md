# index.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/_components/hero/index.tsx`
- **Extension**: .tsx
- **Size**: 5,192 characters, 361 words, 110 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import { useEffect, useState } from 'react';
import { motion } from 'motion/react';

import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';

import { ExternalRoutes } from '@/utils/constants';
import { vujahdayScript } from '../../fonts';
import { CreateError } from './create-error';
import { HighDemand } from './high-demand';
import { MobileEmailCapture } from './mobile-email-capture';
import { UnicornBackground } from './unicorn-background';

export function Hero() {
    const [isShortScreen, setIsShortScreen] = useState(false);

    useEffect(() => {
        const checkScreenHeight = () => {
            setIsShortScreen(window.innerHeight < 700);
        };

        checkScreenHeight();
        window.addEventListener('resize', checkScreenHeight);

        return () => window.removeEventListener('resize', checkScreenHeight);
    }, []);

    return (
        <div className="relative flex h-full w-full flex-col items-center text-center text-lg">
            <UnicornBackground />
            <div className="mb-42 flex h-full w-full flex-col items-center justify-center gap-10 pt-12">
                <div className="relative z-20 flex flex-col items-center gap-3 pt-8 pb-2">
                    {!isShortScreen && (
                        <motion.div
                            className="relative z-20 mb-6 flex flex-col items-center gap-3 pt-4 pb-2"
                            initial={{ opacity: 0, y: -10 }}
                            animate={{ opacity: 1, y: 0 }}
                            transition={{ duration: 0.6, delay: 1.2, ease: 'easeOut' }}
                        >
                            <a
                                href="https://www.ycombinator.com/companies/onlook/jobs/e4gHv1n-founding-engineer-fullstack"
                                target="_blank"
                                rel="noopener noreferrer"
                                className="hover:bg-foreground-secondary/20 border-foreground-secondary/20 text-foreground-secondary inline-flex items-center gap-2 rounded-full border px-3 py-1.5 text-xs backdrop-blur-sm transition-all duration-200 hover:scale-102"
                            >
                                We're hiring engineers
                                <Icons.ArrowRight className="h-4 w-4" />
                            </a>
                        </motion.div>
                    )}
                    <motion.h1
                        className="text-center text-6xl !leading-[0.9] leading-tight font-light"
                        initial={{ opacity: 0, filter: 'blur(4px)' }}
                        animate={{ opacity: 1, filter: 'blur(0px)' }}
                        transition={{ duration: 0.6, ease: 'easeOut' }}
                        style={{ willChange: 'opacity, filter', transform: 'translateZ(0)' }}
                    >
                        Cursor for
                        <br />
                        <span
                            className={`font-normal italic ${vujahdayScript.className} ml-1 text-[4.6rem] leading-[1.0]`}
                        >
                            Designers
                        </span>
                    </motion.h1>
                    <motion.p
                        className="text-foreground-secondary mt-2 max-w-xl text-center text-lg text-balance"
                        initial={{ opacity: 0, filter: 'blur(4px)' }}
                        animate={{ opacity: 1, filter: 'blur(0px)' }}
                        transition={{ duration: 0.6, delay: 0.15, ease: 'easeOut' }}
                        style={{ willChange: 'opacity, filter', transform: 'translateZ(0)' }}
                    >
                        Onlook is a next-generation visual code editor
                        <br />
                        that lets designers and product managers craft
                        <br />
                        web experiences with AI
                    </motion.p>
                    <HighDemand />
                    <CreateError />
                </div>
                <div className="relative z-20 hidden flex-row items-center gap-4 sm:flex">
                    <motion.div
                        initial={{ opacity: 0, y: 10 }}
                        animate={{ opacity: 1, y: 0 }}
                        transition={{ duration: 0.6, delay: 0.4, ease: 'easeOut' }}
                    >
                        <Button
                            asChild
                            className="bg-foreground-primary text-background-primary hover:bg-foreground-hover"
                        >
                            <a
                                href={ExternalRoutes.BOOK_DEMO}
                                target="_blank"
                                rel="noopener noreferrer"
                            >
                                Book a Demo
                                <Icons.ArrowRight className="h-4 w-4" />
                            </a>
                        </Button>
                    </motion.div>
                </div>
                <MobileEmailCapture />
            </div>
        </div>
    );
}

```

## High-Level Overview

This file is located at `apps/web/client/src/app/_components/hero/index.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `Hero`
- `checkScreenHeight`

### Dependencies/Imports

- `react`
- `motion/react`
- `@onlook/ui/button`
- `@onlook/ui/icons`
- `@/utils/constants`
- `../../fonts`
- `./create-error`
- `./high-demand`
- `./mobile-email-capture`
- `./unicorn-background`

## Usage Examples

See the source code above for implementation details.

## Performance & Security Notes

- Review this file for any security-sensitive operations
- Check for proper input validation and error handling
- Ensure no hardcoded credentials or secrets

## Related Files

This file may interact with other files in the repository. See folder documentation for context.

## Tests

Check for corresponding test files in test directories.

---
*Documentation generated by Repo Book Generator v1.0.0*
