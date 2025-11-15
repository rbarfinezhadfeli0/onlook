# Documentation: terminal.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/sandbox/terminal.ts`
- **Type**: TypeScript
- **Size**: 7161 bytes
- **Lines**: 219

## Source Preview

```ts
'use client';

import type { Provider, ProviderTask, ProviderTerminal } from '@onlook/code-provider';
import type { FitAddon } from '@xterm/addon-fit';
import type { Terminal } from '@xterm/xterm';
import { v4 as uuidv4 } from 'uuid';
import type { ErrorManager } from '../error';
// Dynamic imports to avoid SSR issues
let FitAddonClass: typeof FitAddon | null = null;
let TerminalClass: typeof Terminal | null = null;

export enum CLISessionType {
    TERMINAL = 'terminal',
    TASK = 'task',
}

export interface CLISession {
    id: string;
    name: string;
    type: CLISessionType;
    terminal: ProviderTerminal | null;
    // Task is readonly
    task: ProviderTask | null;
    xterm: Terminal | null;
    fitAddon: FitAddon | null;
}

export interface TaskSession extends CLISession {
    type: CLISessionType.TASK;
    task: ProviderTask;
}

export interface TerminalSession extends CLISession {
    type: CLISessionType.TERMINAL;
    terminal: ProviderTerminal;
}

export class CLISessionImpl implements CLISession {
    id: string;
    terminal: ProviderTerminal | null;
    task: ProviderTask | null;
    xterm: Terminal | null;
    fitAddon: FitAddon | null;

    constructor(
        public readonly name: string,
        public readonly type: CLISessionType,
        private readonly provider: Provider,
        private readonly errorManager: ErrorManager,
    ) {
        this.id = uuidv4();
        this.terminal = null;
        this.task = null;
        // Initialize xterm and fitAddon lazily
        this.xterm = null;
        this.fitAddon = null;
    }

    private async ensureXTermLibraries() {
        if (!FitAddonClass || !TerminalClass) {
            try {
                const [fitAddonModule, xtermModule] = await Promise.all([
                    import('@xterm/addon-fit'),
                    import('@xterm/xterm')
                ]);
                FitAddonClass = fitAddonModule.FitAddon;
                TerminalClass = xtermModule.Terminal;
            } catch (error) {
                console.error('Failed to load xterm libraries:', error);
                throw new Error('Failed to load terminal libraries');
            }
        }
    }

    async initTerminal() {
        try {
            await this.ensureXTermLibraries();

            // Initialize xterm and fitAddon
            this.fitAddon = new FitAddonClass!();
            this.xterm = this.createXTerm();
            this.xterm.loadAddon(this.fitAddon);

            const { terminal } = await this.provider.createTerminal({});
            if (!terminal) {
                console.error('Failed to create terminal');
                return;
            }
            this.terminal = terminal;
            terminal.onOutput((data: string) => {
                this.xterm?.write(data);
            });

            this.xterm.onData((data: string) => {
                terminal.write(data);
            });

            // Handle terminal resize
            this.xterm.onResize(({ cols, rows }: { cols: number; rows: number }) => {
                // Check if terminal has resize method
```

## Overview

File located at `apps/web/client/src/components/store/editor/sandbox/terminal.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
