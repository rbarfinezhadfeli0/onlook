# Documentation: input-range.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/inputs/input-range.tsx`
- **Type**: TypeScript
- **Size**: 7191 bytes
- **Lines**: 169

## Source Preview

```tsx
import { UNITS } from '@onlook/constants';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuTrigger,
} from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { debounce } from 'lodash';
import { useEffect, useMemo, useRef, useState } from 'react';

interface InputRangeProps {
    value: number;
    icon?: keyof typeof Icons;
    unit?: string;
    min?: number;
    max?: number;
    step?: number;
    onChange?: (value: number) => void;
    onUnitChange?: (unit: string) => void;
}

export const InputRange = ({
    value,
    icon,
    unit = 'px',
    min = 0,
    max = 500,
    step = 1,
    onChange,
    onUnitChange,
}: InputRangeProps) => {
    const [localValue, setLocalValue] = useState(String(value));
    const rangeRef = useRef<HTMLInputElement>(null);
    const [isDragging, setIsDragging] = useState(false);

    // Create debounced onChange handler
    const debouncedOnChange = useMemo(
        () => debounce((newValue: number) => {
            onChange?.(newValue);
        }, 500),
        [onChange]
    );

    // Cleanup debounce on unmount
    useEffect(() => {
        return () => {
            debouncedOnChange.cancel();
        };
    }, [debouncedOnChange]);

    // Only update localValue when value prop changes and we're not currently editing
    useEffect(() => {
        if (!document.activeElement?.classList.contains('input-range-text')) {
            setLocalValue(String(value));
        }
    }, [value]);

    const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
        const newValue = e.target.value;
        setLocalValue(newValue);
    };

    const handleBlur = () => {
        const numValue = Number(localValue);
        if (!isNaN(numValue)) {
            setLocalValue(String(numValue));
            debouncedOnChange(numValue);
        } else {
            setLocalValue(String(value));
        }
    };

    const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
        if (e.key === 'ArrowUp' || e.key === 'ArrowDown') {
            e.preventDefault();
            const stepValue = e.shiftKey ? step * 10 : step;
            const direction = e.key === 'ArrowUp' ? 1 : -1;
            const currentValue = Number(localValue);
            if (!isNaN(currentValue)) {
                const newValue = currentValue + (stepValue * direction);
                setLocalValue(String(newValue));
                debouncedOnChange(newValue);
            }
        } else if (e.key === 'Enter') {
            handleBlur();
        }
    };

    const handleMouseDown = (e: React.MouseEvent) => {
        if (rangeRef.current) {
            setIsDragging(true);
            document.addEventListener('mousemove', handleMouseMove);
            document.addEventListener('mouseup', handleMouseUp);
        }
    };

    const handleMouseMove = (e: MouseEvent) => {
        if (isDragging && rangeRef.current) {
            const rect = rangeRef.current.getBoundingClientRect();
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/editor-bar/inputs/input-range.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
