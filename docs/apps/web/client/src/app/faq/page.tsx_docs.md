# Documentation: page.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/faq/page.tsx`
- **Type**: TypeScript
- **Size**: 8286 bytes
- **Lines**: 151

## Source Preview

```tsx
'use client';

import { useEffect, useRef, useState } from 'react';
import { FAQDropdown } from '../_components/landing-page/faq-dropdown';
import { CTASection } from '../_components/landing-page/cta-section';
import { WebsiteLayout } from '../_components/website-layout';
import Link from 'next/link';

const faqSections = [
    {
        title: "General",
        anchor: "general",
        faqs: [
            {
                question: "What is Onlook?",
                answer: "Onlook is an open-source, visual editor for websites. It allows teams to create and style prototypes and websites without any coding knowledge."
            },
            {
                question: "What can I use Onlook to do?",
                answer: "Onlook is great for creating websites, prototypes, user interfaces, and designs. Whether you need a quick mockup or a full-fledged website, ask Onlook to craft it for you."
            },
            {
                question: 'Is there a free version of Onlook?',
                answer: 'Yes, Onlook can be self-hosted for free on GitHub. For the hosted cloud version, please contact our team or book a demo. We are working closely with teams to set up the best internal design and code workflow, and are happy to help you get started.',
            },
            {
                question: "What features does Onlook offer?",
                answer: "Onlook offers a comprehensive suite of features including real-time collaboration, design system compliance, importing from GitHub, and more."
            }
        ]
    },
    {
        title: "Product",
        anchor: "product",
        faqs: [
            {
                question: "How do I use Onlook?",
                answer: <>At the core of the experience is an infinite canvas that allows you to design with code as the source of truth. You can select individual elements on the canvas and use the chat to modify them. Learn more about how to use Onlook by reading our <Link href='https://docs.onlook.com' className='underline'>documentation</Link>.</>
            },
            {
                question: "What is the difference between Onlook and other design tools?",
                answer: "Onlook is a visual editor for code. It allows you to create and style your own creations with code as the source of truth, and then collaborate as a team on the code. While it is best suited for creating websites, it can be used for anything visual – presentations, mockups, and more. Because Onlook uses code as the source of truth, the types of designs you can create are unconstrained by Onlook's interface."
            }
        ]
    },
    {
        title: "Payment",
        anchor: "payment",
        faqs: [
            {
                question: "How do I upgrade my plan?",
                answer: "You can upgrade your plan from the billing section in your dashboard."
            },
            {
                question: "What payment methods are accepted?",
                answer: "We accept all major credit cards through Stripe."
            }
        ]
    },
    {
        title: "About",
        anchor: "about",
        faqs: [
            {
                question: "Why was Onlook created?",
                answer: "Both the founders come from either side of the design and development divide. We realized that AI could be the final leap to solve the problem of designers and developers work together. Onlook is a continuous iteration towards the new state-of-the-art for collaboration in code."
            },
            {
                question: "Why is Onlook open-source?",
                answer: "Developers have historically been second-rate citizens in the design process. Onlook was founded to bridge the divide between design and development, and we wanted to make developers first-class citizens alongside designers. We chose to be open-source to give developers transparency into how we are building Onlook and how the work created through Onlook will complement the work of developers."
            },
            {
                question: "Where is Onlook based?",
                answer: "Onlook was founded in Cincinnati, Ohio, USA, and started as a remote-first company between Cincinnati and New York City. After the YC Winter 2025 batch, Onlook opened a barracks in San Francisco. Our open-source contributors are scattered across the world, bringing their unique perspectives and incredible talent to the project as we continue to push the limits of design and development."
            }
        ]
    }
];

export default function FAQPage() {
    const [currentSection, setCurrentSection] = useState(faqSections[0]?.anchor || '');
    const sectionRefs = useRef<(HTMLDivElement | null)[]>([]);
    const faqContainerRef = useRef<HTMLDivElement | null>(null);
    const sidebarRef = useRef<HTMLDivElement | null>(null);
    const [sidebarStyle, setSidebarStyle] = useState<React.CSSProperties>({ position: 'fixed', top: '8rem', right: '2rem', width: '16rem' });

    useEffect(() => {
        const handleScroll = () => {
            // Smart fixed sidebar logic
            const faqContainer = faqContainerRef.current;
            const sidebar = sidebarRef.current;
            if (faqContainer && sidebar) {
                const faqRect = faqContainer.getBoundingClientRect();
                const sidebarHeight = sidebar.offsetHeight;
                const topOffset = 128; // 8rem in px
                const rightOffset = 32; // 2rem in px
                if (faqRect.top > topOffset) {
                    setSidebarStyle({ position: 'fixed', top: `${topOffset}px`, right: `${rightOffset}px`, width: '16rem' });
                } else if (faqRect.bottom - sidebarHeight < topOffset) {
                    setSidebarStyle({ position: 'absolute', top: 'auto', bottom: '0', right: '0', width: '16rem' });
```

## Overview

File located at `apps/web/client/src/app/faq/page.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
