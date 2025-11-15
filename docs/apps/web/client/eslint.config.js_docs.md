# Documentation: eslint.config.js

## File Metadata
- **Path**: `apps/web/client/eslint.config.js`
- **Type**: JavaScript
- **Size**: 537 bytes
- **Lines**: 11

## Source Preview

```js
// For more info, see https://github.com/storybookjs/eslint-plugin-storybook#configuration-flat-config-format
import storybook from "eslint-plugin-storybook";

import baseConfig from "@onlook/eslint/base";
import nextjsConfig, { restrictEnvAccess } from "@onlook/eslint/nextjs";
import reactConfig from "@onlook/eslint/react";

/** @type {import('typescript-eslint').Config} */
export default [{
  ignores: [".next/**"],
}, ...baseConfig, ...reactConfig, ...nextjsConfig, ...restrictEnvAccess, ...storybook.configs["flat/recommended"]];
```

## Overview

File located at `apps/web/client/eslint.config.js` in the Onlook repository.

---
**Generated**: 2025-11-15
