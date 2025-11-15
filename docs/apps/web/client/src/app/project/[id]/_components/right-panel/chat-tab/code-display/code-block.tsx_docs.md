# Documentation: code-block.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/code-display/code-block.tsx`
- **Type**: TypeScript
- **Size**: 1164 bytes
- **Lines**: 39

## Source Preview

```tsx
import { getExtensions } from '@/app/project/[id]/_components/left-panel/code-panel/code-tab/file-content/code-mirror-config';
import { SystemTheme } from '@onlook/models';
import { cn } from '@onlook/ui/utils';
import { basicSetup } from '@uiw/codemirror-extensions-basic-setup';
import CodeMirror from '@uiw/react-codemirror';

export const CodeBlock = ({
    className,
    code,
}: {
    className?: string;
    code: string;
    disableColor?: boolean;
}) => {
    const languageExtension = getExtensions('javascript');
    const extensions = [
        basicSetup({
            lineNumbers: false,
            foldGutter: false,
            highlightActiveLineGutter: false,
        }),
        ...languageExtension,
    ];

    return (
        <div className="flex flex-col w-full h-full">
            <CodeMirror
                value={code}
                readOnly={true}
                className={cn(
                    'flex-1 w-full h-full min-h-full max-h-full overflow-auto',
                    className,
                )}
                theme={SystemTheme.DARK}
                extensions={extensions}
            />
        </div>
    );
};
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/code-display/code-block.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
