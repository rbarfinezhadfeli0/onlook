# Documentation: Dockerfile

## File Metadata
- **Path**: `apps/web/server/Dockerfile`
- **Type**: Source Code
- **Size**: 131 bytes
- **Lines**: 11

## Source Preview

```none
FROM oven/bun:slim

WORKDIR /app

COPY package.json bun.lock ./ 
RUN bun install

COPY . .

EXPOSE 8081

CMD ["bun", "run", "dev"] 
```

## Overview

File located at `apps/web/server/Dockerfile` in the Onlook repository.

---
**Generated**: 2025-11-15
