# Documentation: bun.lock

## File Metadata
- **Path**: `bun.lock`
- **Type**: Source Code
- **Size**: 871180 bytes
- **Lines**: 7257

## Source Preview

```lock
{
  "lockfileVersion": 1,
  "workspaces": {
    "": {
      "name": "@onlook/repo",
      "devDependencies": {
        "@onlook/eslint": "*",
      },
    },
    "apps/backend": {
      "name": "@onlook/backend",
      "devDependencies": {
        "@onlook/typescript": "*",
        "@types/bun": "latest",
        "supabase": "^2.45.5",
      },
      "peerDependencies": {
        "typescript": "^5.0.0",
      },
    },
    "apps/web": {
      "name": "@onlook/web",
      "devDependencies": {
        "@types/bun": "latest",
      },
      "peerDependencies": {
        "typescript": "^5",
      },
    },
    "apps/web/client": {
      "name": "@onlook/web-client",
      "version": "0.1.0",
      "dependencies": {
        "@ai-sdk/provider-utils": "^3.0.10",
        "@ai-sdk/react": "2.0.60",
        "@codemirror/lang-css": "^6.2.0",
        "@codemirror/lang-html": "^6.4.7",
        "@codemirror/lang-javascript": "^6.2.3",
        "@codemirror/lang-json": "^6.0.1",
        "@codemirror/lang-markdown": "^6.1.7",
        "@onlook/code-provider": "*",
        "@onlook/constants": "*",
        "@onlook/db": "*",
        "@onlook/email": "*",
        "@onlook/fonts": "*",
        "@onlook/github": "*",
        "@onlook/growth": "*",
        "@onlook/image-server": "*",
        "@onlook/models": "*",
        "@onlook/parser": "*",
        "@onlook/penpal": "*",
        "@onlook/rpc": "*",
        "@onlook/stripe": "*",
        "@onlook/ui": "*",
        "@onlook/utility": "*",
        "@opentelemetry/api-logs": "0.57.2",
        "@opentelemetry/instrumentation": "0.57.2",
        "@opentelemetry/sdk-logs": "0.57.2",
        "@storybook/test": "^8.6.14",
        "@supabase/ssr": "^0.6.1",
        "@t3-oss/env-nextjs": "^0.12.0",
        "@tanstack/react-query": "^5.69.0",
        "@trpc/client": "^11.0.0",
        "@trpc/react-query": "^11.0.0",
        "@trpc/server": "^11.0.0",
        "@uiw/codemirror-extensions-basic-setup": "^4.23.10",
        "@uiw/react-codemirror": "^4.23.10",
        "@vercel/otel": "^1.13.0",
        "@xterm/addon-fit": "^0.10.0",
        "@xterm/xterm": "^5.5.0",
        "@zenfs/core": "2.4.0",
        "@zenfs/dom": "1.2.5",
        "ai": "5.0.26",
        "blob-util": "^2.0.2",
        "class-variance-authority": "^0.7.1",
        "clsx": "^2.1.1",
        "culori": "^4.0.1",
        "date-fns": "^4.1.0",
        "flexsearch": "^0.8.160",
        "freestyle-sandboxes": "^0.0.78",
        "gleap": "^14.8.8",
        "langfuse-vercel": "^3.38.4",
        "localforage": "^1.10.0",
        "lru-cache": "^11.2.1",
        "lucide-react": "^0.486.0",
        "mobx-react-lite": "^4.1.0",
        "motion": "^12.23.19",
        "next": "16.0.0",
        "next-intl": "^4.0.2",
        "next-themes": "^0.4.6",
        "octokit": "^5.0.3",
        "penpal": "^7.0.4",
        "posthog-js": "^1.246.0",
        "posthog-node": "^4.17.2",
        "prosemirror-commands": "^1.7.1",
        "prosemirror-history": "^1.4.1",
        "prosemirror-keymap": "^1.2.2",
        "react": "19.2.0",
        "react-arborist": "^3.4.3",
        "react-codemirror-merge": "4.23.10",
```

## Overview

File located at `bun.lock` in the Onlook repository.

---
**Generated**: 2025-11-15
