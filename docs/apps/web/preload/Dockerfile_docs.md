# Documentation: Dockerfile

## File Metadata
- **Path**: `apps/web/preload/Dockerfile`
- **Type**: Source Code
- **Size**: 342 bytes
- **Lines**: 19

## Source Preview

```none
# Use the official Bun image
FROM oven/bun:slim

# Set working directory
WORKDIR /app

# Copy package.json and bun.lockb (if they exist)
COPY package.json bun.lock ./

# Install dependencies
RUN bun install

# Copy the rest of the application
COPY . .

# Expose port 8083
EXPOSE 8083

# Start the server
CMD ["bun", "run" ,"server/index.ts"] 
```

## Overview

File located at `apps/web/preload/Dockerfile` in the Onlook repository.

---
**Generated**: 2025-11-15
