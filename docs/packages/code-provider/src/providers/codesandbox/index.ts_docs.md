# Documentation: index.ts

## File Metadata
- **Path**: `packages/code-provider/src/providers/codesandbox/index.ts`
- **Type**: TypeScript
- **Size**: 16018 bytes
- **Lines**: 558

## Source Preview

```ts
import {
    CodeSandbox,
    Command,
    Sandbox,
    Task,
    Terminal,
    WebSocketSession,
    type SandboxBrowserSession,
    type Watcher,
} from '@codesandbox/sdk';
import { connectToSandbox } from '@codesandbox/sdk/browser';
import {
    Provider,
    ProviderBackgroundCommand,
    ProviderFileWatcher,
    ProviderTask,
    ProviderTerminal,
    type CopyFileOutput,
    type CopyFilesInput,
    type CreateDirectoryInput,
    type CreateDirectoryOutput,
    type CreateProjectInput,
    type CreateProjectOutput,
    type CreateSessionInput,
    type CreateSessionOutput,
    type CreateTerminalInput,
    type CreateTerminalOutput,
    type DeleteFilesInput,
    type DeleteFilesOutput,
    type DownloadFilesInput,
    type DownloadFilesOutput,
    type GetTaskInput,
    type GetTaskOutput,
    type GitStatusInput,
    type GitStatusOutput,
    type InitializeInput,
    type InitializeOutput,
    type ListFilesInput,
    type ListFilesOutput,
    type ListProjectsInput,
    type ListProjectsOutput,
    type PauseProjectInput,
    type PauseProjectOutput,
    type ProviderTerminalShellSize,
    type ReadFileInput,
    type ReadFileOutput,
    type RenameFileInput,
    type RenameFileOutput,
    type SetupInput,
    type SetupOutput,
    type StatFileInput,
    type StatFileOutput,
    type StopProjectInput,
    type StopProjectOutput,
    type TerminalBackgroundCommandInput,
    type TerminalBackgroundCommandOutput,
    type TerminalCommandInput,
    type TerminalCommandOutput,
    type WatchEvent,
    type WatchFilesInput,
    type WatchFilesOutput,
    type WriteFileInput,
    type WriteFileOutput,
} from '../../types';
import { listFiles } from './utils/list-files';
import { readFile } from './utils/read-file';
import { writeFile } from './utils/write-file';

export interface CodesandboxProviderOptions {
    sandboxId?: string;
    userId?: string;
    keepActiveWhileConnected?: boolean;
    initClient?: boolean;
    // returns a session object used by codesandbox SDK
    // only populate this property in the browser
    getSession?: (sandboxId: string, userId?: string) => Promise<SandboxBrowserSession | null>;
}

export interface CodesandboxCreateSessionInput extends CreateSessionInput {}
export interface CodesandboxCreateSessionOutput
    extends CreateSessionOutput,
        SandboxBrowserSession {}

export class CodesandboxProvider extends Provider {
    private readonly options: CodesandboxProviderOptions;

    private sandbox: Sandbox | null = null;
    private _client: WebSocketSession | null = null;

    constructor(options: CodesandboxProviderOptions) {
        super();
        this.options = options;
    }

    // may be removed in the future once the code completely interfaces through the provider
    get client() {
        return this._client;
    }

    async initialize(input: InitializeInput): Promise<InitializeOutput> {
```

## Overview

File located at `packages/code-provider/src/providers/codesandbox/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
