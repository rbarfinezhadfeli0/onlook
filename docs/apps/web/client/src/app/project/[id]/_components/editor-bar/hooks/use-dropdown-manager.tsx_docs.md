# use-dropdown-manager.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/hooks/use-dropdown-manager.tsx`
- **Extension**: .tsx
- **Size**: 4,301 characters, 386 words, 135 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import type { ReactNode } from 'react';
import { createContext, useCallback, useContext, useEffect, useRef, useState } from 'react';

interface DropdownManagerContextType {
    openDropdownId: string | null;
    registerDropdown: (id: string, onClose: () => void) => void;
    unregisterDropdown: (id: string) => void;
    openDropdown: (id: string) => void;
    closeDropdown: (id: string) => void;
    closeAllDropdowns: () => void;
}

const DropdownManagerContext = createContext<DropdownManagerContextType | null>(null);

interface DropdownManagerProviderProps {
    children: ReactNode;
}

export const DropdownManagerProvider = ({ children }: DropdownManagerProviderProps) => {
    const [openDropdownId, setOpenDropdownId] = useState<string | null>(null);
    const [dropdownCallbacks, setDropdownCallbacks] = useState<Map<string, () => void>>(new Map());

    const registerDropdown = useCallback((id: string, onClose: () => void) => {
        setDropdownCallbacks(prev => new Map(prev).set(id, onClose));
    }, []);

    const unregisterDropdown = useCallback((id: string) => {
        setDropdownCallbacks(prev => {
            const newMap = new Map(prev);
            newMap.delete(id);
            return newMap;
        });
    }, []);

    const openDropdown = useCallback((id: string) => {
        // Close the currently open dropdown if it's different
        if (openDropdownId && openDropdownId !== id) {
            const closeCallback = dropdownCallbacks.get(openDropdownId);
            if (closeCallback) {
                closeCallback();
            }
        }
        setOpenDropdownId(id);
    }, [openDropdownId, dropdownCallbacks]);

    const closeDropdown = useCallback((id: string) => {
        if (openDropdownId === id) {
            setOpenDropdownId(null);
        }
    }, [openDropdownId]);

    const closeAllDropdowns = useCallback(() => {
        if (openDropdownId) {
            const closeCallback = dropdownCallbacks.get(openDropdownId);
            if (closeCallback) {
                closeCallback();
            }
        }
        setOpenDropdownId(null);
    }, [openDropdownId, dropdownCallbacks]);

    const contextValue: DropdownManagerContextType = {
        openDropdownId,
        registerDropdown,
        unregisterDropdown,
        openDropdown,
        closeDropdown,
        closeAllDropdowns,
    };

    return (
        <DropdownManagerContext.Provider value={contextValue}>
            {children}
        </DropdownManagerContext.Provider>
    );
};

export const useDropdownManager = () => {
    const context = useContext(DropdownManagerContext);
    if (!context) {
        throw new Error('useDropdownManager must be used within a DropdownManagerProvider');
    }
    return context;
};

interface UseDropdownControlProps {
    id: string;
    onOpenChange?: (open: boolean) => void;
    isOverflow?: boolean;
}

export const useDropdownControl = ({ id, onOpenChange, isOverflow = false }: UseDropdownControlProps) => {
    const { openDropdownId, registerDropdown, unregisterDropdown, openDropdown, closeDropdown } = useDropdownManager();
    const [isOpen, setIsOpen] = useState(false);

    const handleOpenChange = useCallback((open: boolean) => {
        if (open) {
            openDropdown(id);
            setIsOpen(true);
        } else {
            closeDropdown(id);
            setIsOpen(false);
        }
        onOpenChange?.(open);
    }, [id, openDropdown, closeDropdown, onOpenChange]);

    const onOpenChangeRef = useRef(onOpenChange);
    onOpenChangeRef.current = onOpenChange;

    const stableHandleClose = useCallback(() => {
        if (isOverflow) return;
        setIsOpen(false);
        onOpenChangeRef.current?.(false);
    }, [isOverflow]);

    useEffect(() => {
        registerDropdown(id, stableHandleClose);
        return () => unregisterDropdown(id);
    }, [id, registerDropdown, unregisterDropdown, stableHandleClose]);

    useEffect(() => {
        const shouldBeOpen = openDropdownId === id;
        if (!isOverflow && shouldBeOpen !== isOpen) {
            setIsOpen(shouldBeOpen);
            onOpenChangeRef.current?.(shouldBeOpen);
        }
    }, [openDropdownId, id, isOverflow]);

    return {
        isOpen,
        onOpenChange: handleOpenChange,
    };
}; 
```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/editor-bar/hooks/use-dropdown-manager.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `DropdownManagerProvider`
- `useDropdownManager`
- `useDropdownControl`

### Dependencies/Imports

- `react`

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
