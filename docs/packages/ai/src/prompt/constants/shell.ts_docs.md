# Documentation: shell.ts

## File Metadata
- **Path**: `packages/ai/src/prompt/constants/shell.ts`
- **Type**: TypeScript
- **Size**: 992 bytes
- **Lines**: 14

## Source Preview

```ts
export const SHELL_PROMPT = `Using tools, you can suggest UNIX shell commands for users to run. Only suggest complete shell commands that are ready to execute, without placeholders.
Only suggest at most a few shell commands at a time, not more than 3.
<important>Do not suggest shell commands for running the project, such as bun run dev. The project will already be running.</important>

IMPORTANT: This project uses Bun as the package manager. Always suggest Bun commands:
- Use "bun install" instead of "npm install"  
- Use "bun add <package>" instead of "npm install <package>"
- Use "bun run <script>" instead of "npm run <script>"
- Use "bunx <command>" instead of "npx <command>"

Examples of when to suggest shell commands:
- If you changed a CLI program, suggest the command to run it to see the new behavior.
- If you added a test, suggest how to run it with the testing tool used by the project.
- If your code changes add new dependencies, suggest the command to install them.`;
```

## Overview

File located at `packages/ai/src/prompt/constants/shell.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
