# Documentation: mobile-email-capture.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/hero/mobile-email-capture.tsx`
- **Type**: TypeScript
- **Size**: 20216 bytes
- **Lines**: 467

## Source Preview

```tsx
'use client';

import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons/index';
import { Input } from '@onlook/ui/input';
import { motion } from 'motion/react';
import React, { useCallback, useEffect, useRef, useState } from 'react';

interface FormData {
    name: string;
    email: string;
    utm_source: string;
    utm_medium: string;
    utm_campaign: string;
    utm_term: string;
    utm_content: string;
}

// Constants for better maintainability
const MEASUREMENT_DELAY = 100; // ms - delay for DOM measurement
const SUCCESS_TIMEOUT = 7000; // ms - how long to show success message

export function MobileEmailCapture() {
    const [showEmailForm, setShowEmailForm] = useState(false);
    const [containerHeight, setContainerHeight] = useState<number>(140); // Increased default height for notification
    const notificationRef = useRef<HTMLDivElement>(null);
    const formRef = useRef<HTMLDivElement>(null);
    const nameInputRef = useRef<HTMLInputElement>(null);
    const emailInputRef = useRef<HTMLInputElement>(null);
    const successTimeoutRef = useRef<NodeJS.Timeout | null>(null);
    const measurementTimerRef = useRef<NodeJS.Timeout | null>(null);
    const resizeTimerRef = useRef<NodeJS.Timeout | null>(null);
    const initialUtmsRef = useRef<{
        utm_source: string;
        utm_medium: string;
        utm_campaign: string;
        utm_term: string;
        utm_content: string;
    } | null>(null);
    const [formData, setFormData] = useState<FormData>({
        name: '',
        email: '',
        utm_source: '',
        utm_medium: '',
        utm_campaign: '',
        utm_term: '',
        utm_content: ''
    });
    const [isSubmitting, setIsSubmitting] = useState(false);
    const [showSuccess, setShowSuccess] = useState(false);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        if (typeof window !== 'undefined' && initialUtmsRef.current === null) {
            const urlParams = new URLSearchParams(window.location.search);
            const utmValues = {
                utm_source: urlParams.get('utm_source') || '',
                utm_medium: urlParams.get('utm_medium') || '',
                utm_campaign: urlParams.get('utm_campaign') || '',
                utm_term: urlParams.get('utm_term') || '',
                utm_content: urlParams.get('utm_content') || ''
            };

            // Cache initial UTM values for the entire session
            initialUtmsRef.current = utmValues;

            setFormData(prev => ({
                ...prev,
                ...utmValues
            }));
        }
    }, []);

    const handleInputChange = (field: keyof FormData, value: string) => {
        setFormData(prev => ({ ...prev, [field]: value }));
        setError(null);
    };

    // Email validation function
    const isValidEmail = (email: string): boolean => {
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        return emailRegex.test(email.trim());
    };

    // Handle Enter key press in name field
    const handleNameKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
        if (e.key === 'Enter') {
            e.preventDefault();
            emailInputRef.current?.focus();
        }
    };

    // Handle Enter key press in email field
    const handleEmailKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
        if (e.key === 'Enter') {
            e.preventDefault();
            if (isValidEmail(formData.email) && formData.name.trim()) {
                handleSubmit(e);
            }
        }
```

## Overview

File located at `apps/web/client/src/app/_components/hero/mobile-email-capture.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
