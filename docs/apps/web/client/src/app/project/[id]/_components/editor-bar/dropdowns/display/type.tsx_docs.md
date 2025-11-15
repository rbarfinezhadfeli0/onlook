# Documentation: type.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/dropdowns/display/type.tsx`
- **Type**: TypeScript
- **Size**: 1108 bytes
- **Lines**: 29

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { memo, useEffect, useState } from 'react';
import { InputRadio } from '../../inputs/input-radio';
import { layoutTypeOptions } from './index';

export const TypeInput = memo(() => {
    const editorEngine = useEditorEngine();
    const [value, setValue] = useState<string>(
        editorEngine.style.selectedStyle?.styles.computed.display ?? 'block',
    );

    useEffect(() => {
        setValue(editorEngine.style.selectedStyle?.styles.computed.display ?? 'block');
    }, [editorEngine.style.selectedStyle?.styles.computed.display]);

    return (
        <div className="flex items-center gap-0">
            <span className="text-sm text-muted-foreground w-20"> Type </span>
            <InputRadio
                options={Object.values(layoutTypeOptions)}
                value={value}
                onChange={(newValue) => {
                    setValue(newValue);
                    editorEngine.style.update('display', newValue);
                }}
                className="flex-1"
            />
        </div>
    );
});
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/editor-bar/dropdowns/display/type.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
