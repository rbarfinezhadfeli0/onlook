# terminal.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/bottom-bar/terminal.tsx`
- **Extension**: .tsx
- **Size**: 4,263 characters, 370 words, 127 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import '@xterm/xterm/css/xterm.css';

import { useEditorEngine } from '@/components/store/editor';
import { cn } from '@onlook/ui/utils';
import { type ITheme } from '@xterm/xterm';
import { observer } from 'mobx-react-lite';
import { useTheme } from 'next-themes';
import { memo, useEffect, useRef } from 'react';

interface TerminalProps {
    hidden: boolean;
    terminalSessionId: string;
    branchId?: string;
    isActive?: boolean;
}

const TERMINAL_THEME: Record<'LIGHT' | 'DARK', ITheme> = {
    LIGHT: {
        background: '#ffffff',
        foreground: '#2d2d2d',
        cursor: '#333333',
        cursorAccent: '#ffffff',
        black: '#2d2d2d',
        red: '#d64646',
        green: '#4e9a06',
        yellow: '#c4a000',
        blue: '#3465a4',
        magenta: '#75507b',
        cyan: '#06989a',
        white: '#d3d7cf',
        brightBlack: '#555753',
        brightRed: '#ef2929',
        brightGreen: '#8ae234',
        brightYellow: '#fce94f',
        brightBlue: '#729fcf',
        brightMagenta: '#ad7fa8',
        brightCyan: '#34e2e2',
        brightWhite: '#eeeeec',
        selectionBackground: '#bfbfbf',
    },
    DARK: {}, // Use default dark theme
};

export const Terminal = memo(observer(({ hidden = false, terminalSessionId, branchId, isActive = true }: TerminalProps) => {
    const editorEngine = useEditorEngine();

    // Get terminal session from the appropriate branch's sandbox
    const terminalSession =
        branchId
            ? editorEngine.branches.getSandboxById(branchId)?.session?.getTerminalSession(terminalSessionId)
            : editorEngine.activeSandbox?.session?.getTerminalSession(terminalSessionId);
    const containerRef = useRef<HTMLDivElement>(null);
    const { theme } = useTheme();

    // Mount xterm to DOM
    useEffect(() => {
        if (hidden || !isActive || !containerRef.current || !terminalSession?.xterm) return;
        // Only open if not already attached
        if (!terminalSession.xterm.element || terminalSession.xterm.element.parentElement !== containerRef.current) {
            terminalSession.xterm.open(containerRef.current);
            // Ensure proper sizing after opening
            setTimeout(() => {
                if (terminalSession?.fitAddon && containerRef.current && !hidden && isActive) {
                    terminalSession.fitAddon.fit();
                }
            }, 100);
        }
        return () => {
            // Detach xterm from DOM on unmount (but do not dispose)
            if (
                terminalSession?.xterm?.element &&
                containerRef.current &&
                terminalSession?.xterm?.element?.parentElement === containerRef.current
            ) {
                containerRef.current.innerHTML = '';
            }
        };
    }, [terminalSessionId, terminalSession, branchId, hidden, isActive]);

    useEffect(() => {
        if (terminalSession?.xterm) {
            terminalSession.xterm.options.theme = theme === 'light' ? TERMINAL_THEME.LIGHT : TERMINAL_THEME.DARK;
        }
    }, [theme, terminalSession]);

    useEffect(() => {
        if (!hidden && isActive && terminalSession?.xterm) {
            setTimeout(() => {
                terminalSession.xterm?.focus();
                // Fit terminal when it becomes visible
                if (terminalSession.fitAddon) {
                    terminalSession.fitAddon.fit();
                }
            }, 100);
        }
    }, [hidden, isActive, terminalSession]);

    // Handle container resize
    useEffect(() => {
        if (!containerRef.current || !terminalSession?.fitAddon || hidden || !isActive) return;

        const resizeObserver = new ResizeObserver(() => {
            if (!hidden && isActive) {
                terminalSession.fitAddon?.fit();
            }
        });

        resizeObserver.observe(containerRef.current);

        return () => {
            resizeObserver.disconnect();
        };
    }, [terminalSession, hidden, isActive]);

    return (
        <div
            ref={containerRef}
            className={cn(
                'h-full w-full p-2 transition-opacity duration-200',
                hidden ? 'opacity-0' : 'opacity-100 delay-300',
            )}
        />
    );
}));

```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/bottom-bar/terminal.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Dependencies/Imports

- `@/components/store/editor`
- `@onlook/ui/utils`
- `@xterm/xterm`
- `mobx-react-lite`
- `next-themes`
- `react`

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
