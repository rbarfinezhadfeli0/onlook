# Documentation: code-diff.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/code-display/code-diff.tsx`
- **Type**: TypeScript
- **Size**: 1027 bytes
- **Lines**: 30

## Source Preview

```tsx
import { SystemTheme } from '@onlook/models';
import { useTheme } from 'next-themes';
import CodeMirrorMerge from 'react-codemirror-merge';
import { getExtensions } from '../../../left-panel/code-panel/code-tab/file-content/code-mirror-config';
interface CodeDiffProps {
    originalCode: string;
    modifiedCode: string;
    language?: string;
    showLineNumbers?: boolean;
    variant?: 'minimal' | 'normal';
}

const Original = CodeMirrorMerge.Original;
const Modified = CodeMirrorMerge.Modified;

export const CodeDiff = ({ originalCode, modifiedCode }: CodeDiffProps) => {
    const { theme } = useTheme();

    const extensions = getExtensions('javascript');

    return (
        <CodeMirrorMerge
            orientation="a-b"
            theme={theme === SystemTheme.DARK ? SystemTheme.DARK : SystemTheme.LIGHT}
        >
            <Original value={originalCode} extensions={extensions} readOnly />
            <Modified value={modifiedCode} extensions={extensions} readOnly />
        </CodeMirrorMerge>
    );
};
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/code-display/code-diff.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
