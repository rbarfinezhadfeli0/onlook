# Documentation: docker-compose.yml

## File Metadata
- **Path**: `docker-compose.yml`
- **Type**: YAML
- **Size**: 281 bytes
- **Lines**: 17

## Source Preview

```yml
name: onlook

services:
  web-client:
    build:
      context: .
      dockerfile: Dockerfile
    env_file:
      - apps/web/client/.env
    ports:
      - "3000:3000"
    restart: unless-stopped
    network_mode: host

networks:
  supabase_network_onlook-web:
    external: true
```

## Overview

File located at `docker-compose.yml` in the Onlook repository.

---
**Generated**: 2025-11-15
