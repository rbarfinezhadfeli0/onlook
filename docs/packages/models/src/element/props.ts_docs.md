# Documentation: props.ts

## File Metadata
- **Path**: `packages/models/src/element/props.ts`
- **Type**: TypeScript
- **Size**: 452 bytes
- **Lines**: 26

## Source Preview

```ts
interface ParsedProps {
    type: 'props';
    props: NodeProps[];
}

export enum PropsType {
    String = 'string',
    Number = 'number',
    Boolean = 'boolean',
    Object = 'object',
    Array = 'array',
    Code = 'code',
}

export interface NodeProps {
    key: any;
    value: any;
    type: PropsType;
}

interface PropsParsingError {
    type: 'error';
    reason: string;
}

export type PropsParsingResult = ParsedProps | PropsParsingError;
```

## Overview

File located at `packages/models/src/element/props.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
