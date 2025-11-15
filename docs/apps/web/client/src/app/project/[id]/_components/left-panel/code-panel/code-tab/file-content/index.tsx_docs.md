# index.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/file-content/index.tsx`
- **Extension**: .tsx
- **Size**: 4,194 characters, 331 words, 106 lines
- **Language**: typescript

## Original Source

```typescript
import { EditorView } from '@codemirror/view';
import { pathsEqual } from '@onlook/utility';
import { type RefObject, useEffect, useState } from 'react';
import type { CodeNavigationTarget } from '@onlook/models';
import type { EditorFile } from '../shared/types';
import { isDirty } from '../shared/utils';
import { CodeEditor } from './code-editor';
import { UnsavedChangesDialog } from './unsaved-changes-dialog';

interface CodeEditorAreaProps {
    openedFiles: EditorFile[];
    activeFile: EditorFile | null;
    showUnsavedDialog: boolean;
    navigationTarget: CodeNavigationTarget | null;
    editorViewsRef: RefObject<Map<string, EditorView>>;
    onSaveFile: () => Promise<void>;
    onSaveAndCloseFiles: () => Promise<void>;
    onUpdateFileContent: (fileId: string, content: string) => void;
    onDiscardChanges: () => void;
    onCancelUnsaved: () => void;
    fileCountToClose?: number;
    onSelectionChange?: (selection: { from: number; to: number; text: string } | null) => void;
    onAddSelectionToChat?: (selection: { from: number; to: number; text: string }) => void;
    onFocusChatInput?: () => void;
}

export const CodeEditorArea = ({
    openedFiles,
    activeFile,
    showUnsavedDialog,
    navigationTarget,
    editorViewsRef,
    onSaveFile,
    onSaveAndCloseFiles,
    onUpdateFileContent,
    onDiscardChanges,
    onCancelUnsaved,
    fileCountToClose,
    onSelectionChange,
    onAddSelectionToChat,
    onFocusChatInput,
}: CodeEditorAreaProps) => {
    const [activeFileIsDirty, setActiveFileIsDirty] = useState(false);

    useEffect(() => {
        // Guard setActiveFileIsDirty being called after 
        // the component is unmounted because isDirty is async
        let isMounted = true;

        async function checkDirty() {
            if (!activeFile) {
                setActiveFileIsDirty(false);
                return;
            }
            const dirty = await isDirty(activeFile);
            if (isMounted) {
                setActiveFileIsDirty(dirty);
            }
        }

        void checkDirty();

        return () => {
            isMounted = false;
        };
    }, [activeFile]);

    return (
        <div className="flex-1 relative overflow-hidden">
            <div className="h-full">
                {openedFiles.length === 0 || !activeFile ? (
                    <div className="absolute inset-0 flex items-center justify-center z-10">
                        <div className="text-center text-muted-foreground text-base">
                            Open a file or select an element on the page.
                        </div>
                    </div>
                ) : (
                    // Codemirror keeps track of editor history
                    // having one for each opened file will make a better experience despite the overhead
                    openedFiles.map((file) => (
                        <CodeEditor
                            key={file.path}
                            file={file}
                            isActive={pathsEqual(activeFile?.path, file.path)}
                            navigationTarget={pathsEqual(navigationTarget?.filePath, file.path) ? navigationTarget : null}
                            editorViewsRef={editorViewsRef}
                            onSaveFile={onSaveFile}
                            onUpdateFileContent={onUpdateFileContent}
                            onSelectionChange={pathsEqual(activeFile?.path, file.path) ? onSelectionChange : undefined}
                            onAddSelectionToChat={pathsEqual(activeFile?.path, file.path) ? onAddSelectionToChat : undefined}
                            onFocusChatInput={pathsEqual(activeFile?.path, file.path) ? onFocusChatInput : undefined}
                        />
                    ))
                )}
            </div>
            {activeFileIsDirty && showUnsavedDialog && (
                <UnsavedChangesDialog
                    onSave={onSaveAndCloseFiles}
                    onDiscard={onDiscardChanges}
                    onCancel={() => { onCancelUnsaved(); }}
                    fileCount={fileCountToClose}
                />
            )}
        </div>
    );
};
```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/file-content/index.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `CodeEditorArea`
- `checkDirty`

### Dependencies/Imports

- `@codemirror/view`
- `@onlook/utility`
- `react`
- `../shared/utils`
- `./code-editor`
- `./unsaved-changes-dialog`

## Usage Examples

See the source code above for implementation details.

## Performance & Security Notes

- Review this file for any security-sensitive operations
- Check for proper input validation and error handling
- Ensure no hardcoded credentials or secrets

## Related Files

This file may interact with other files in the repository. See folder documentation for context.

## Tests

Check for corresponding test files in test directories.

---
*Documentation generated by Repo Book Generator v1.0.0*
