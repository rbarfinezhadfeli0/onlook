# Documentation: server.ts

## File Metadata
- **Path**: `apps/web/server/src/server.ts`
- **Type**: TypeScript
- **Size**: 1120 bytes
- **Lines**: 38

## Source Preview

```ts
import ws from '@fastify/websocket';
import type { EditorServerOptions } from '@onlook/rpc';
import { fastifyTRPCPlugin } from '@trpc/server/adapters/fastify';
import fastify from 'fastify';
import { appRouter } from './router';
import { createContext } from './router/context';

export function createServer(opts: EditorServerOptions) {
    const dev = opts.dev ?? true;
    const port = opts.port ?? 8080;
    const trpcPrefix = opts.prefix ?? '/api/trpc';
    const server = fastify({ logger: dev });

    server.register(ws);
    server.register(fastifyTRPCPlugin, {
        prefix: trpcPrefix,
        useWSS: true,
        trpcOptions: { router: appRouter, createContext },
    });

    server.get('/', async () => {
        return { hello: 'onlook' };
    });

    const stop = async () => {
        await server.close();
    };
    const start = async () => {
        try {
            await server.listen({ port });
            console.log('listening on port', port);
        } catch (err) {
            server.log.error(err);
            process.exit(1);
        }
    };

    return { server, start, stop };
}
```

## Overview

File located at `apps/web/server/src/server.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
