# Documentation: page.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/privacy-policy/page.tsx`
- **Type**: TypeScript
- **Size**: 18846 bytes
- **Lines**: 219

## Source Preview

```tsx
'use client';

import { WebsiteLayout } from '../_components/website-layout';

export default function PrivacyPage() {
    return (
        <WebsiteLayout showFooter={true}>
            <main className="flex-1 pt-16">
                <div className="max-w-4xl mx-auto px-8 py-16">
                    <h1 className="text-4xl font-light text-foreground-primary mb-8">Privacy Policy</h1>
                    <p className="text-foreground-secondary mb-8">Effective date November 8, 2024</p>

                    <div className="prose prose-invert max-w-none">
                        <p className="text-foreground-secondary mb-8">
                            If you have any questions, please write to us at contact@onlook.com
                        </p>

                        <h2 className="text-2xl font-light text-foreground-primary mt-12 mb-6">Introduction</h2>
                        <p className="text-foreground-secondary mb-6">
                            At Onlook, we take your privacy seriously. Please read this Privacy Policy to learn how we treat your personal data. <strong>By using or accessing our Services in any manner, you acknowledge that you accept the practices and policies outlined below, and you hereby consent that we will collect, use and disclose your information as described in this Privacy Policy.</strong>
                        </p>
                        <p className="text-foreground-secondary mb-6">
                            Remember that your use of Onlook's Services is at all times subject to our Terms of Use, which incorporates this Privacy Policy. Any terms we use in this Policy without defining them have the definitions given to them in the Terms of Use.
                        </p>
                        <p className="text-foreground-secondary mb-6">
                            As we continually work to improve our Services, we may need to change this Privacy Policy from time to time. We will alert you of material changes by placing a notice on the Onlook website, by sending you an email and/or by some other means. Please note that if you've opted not to receive legal notice emails from us (or you haven't provided us with your email address), those legal notices will still govern your use of the Services, and you are still responsible for reading and understanding them. If you use the Services after any changes to the Privacy Policy have been posted, that means you agree to all of the changes.
                        </p>

                        <h2 className="text-2xl font-light text-foreground-primary mt-12 mb-6">Privacy Policy Table of Contents</h2>
                        <ul className="text-foreground-secondary mb-6 list-disc pl-6">
                            <li>What this Privacy Policy Covers</li>
                            <li>Personal Data</li>
                            <li>How We Disclose Your Personal Data</li>
                            <li>Tracking Tools, Advertising and Opt-Out</li>
                            <li>Data Security</li>
                            <li>Personal Data of Children</li>
                            <li>Other State Law Privacy Rights</li>
                            <li>Contact Information</li>
                        </ul>

                        <h2 className="text-2xl font-light text-foreground-primary mt-12 mb-6">What this Privacy Policy Covers</h2>
                        <p className="text-foreground-secondary mb-6">
                            This Privacy Policy covers how we treat Personal Data that we gather when you access or use our Services. "Personal Data" means any information that identifies or relates to a particular individual and also includes information referred to as "personally identifiable information" or "personal information" under applicable data privacy laws, rules or regulations. This Privacy Policy does not cover the practices of companies we don't own or control or people we don't manage.
                        </p>

                        <h2 className="text-2xl font-light text-foreground-primary mt-12 mb-6">Personal Data</h2>
                        <h3 className="text-xl font-light text-foreground-primary mt-8 mb-4">Categories of Personal Data We Collect</h3>
                        <p className="text-foreground-secondary mb-6">
                            This chart details the categories of Personal Data that we collect and have collected over the past 12 months:
                        </p>

                        <div className="overflow-x-auto mb-8">
                            <table className="w-full border-collapse">
                                <thead>
                                    <tr className="border-b border-foreground-primary/10">
                                        <th className="text-left p-4 text-foreground-primary">Category of Personal Data</th>
                                        <th className="text-left p-4 text-foreground-primary">Business or Commercial Purpose(s)</th>
                                        <th className="text-left p-4 text-foreground-primary">Categories of Third Parties</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr className="border-b border-foreground-primary/10">
                                        <td className="p-4 text-foreground-secondary">Profile or Contact Data</td>
                                        <td className="p-4 text-foreground-secondary">
                                            • Providing, Customizing and Improving the Services<br />
                                            • Corresponding with You
                                        </td>
                                        <td className="p-4 text-foreground-secondary">Service Providers</td>
                                    </tr>
                                    <tr className="border-b border-foreground-primary/10">
                                        <td className="p-4 text-foreground-secondary">Payment Data</td>
                                        <td className="p-4 text-foreground-secondary">Providing, Customizing and Improving the Services</td>
                                        <td className="p-4 text-foreground-secondary">Service Providers (Stripe, Inc)</td>
                                    </tr>
                                    <tr className="border-b border-foreground-primary/10">
                                        <td className="p-4 text-foreground-secondary">Device/IP Data</td>
                                        <td className="p-4 text-foreground-secondary">
                                            • Providing, Customizing and Improving the Services<br />
                                            • Marketing the Services
                                        </td>
                                        <td className="p-4 text-foreground-secondary">
                                            • Service Providers<br />
                                            • Advertising Partners
                                        </td>
                                    </tr>
                                    <tr className="border-b border-foreground-primary/10">
                                        <td className="p-4 text-foreground-secondary">Web Analytics</td>
                                        <td className="p-4 text-foreground-secondary">
                                            • Providing, Customizing and Improving the Services<br />
                                            • Marketing the Services
                                        </td>
                                        <td className="p-4 text-foreground-secondary">
                                            • Service Providers<br />
                                            • Advertising Partners
                                        </td>
                                    </tr>
                                    <tr className="border-b border-foreground-primary/10">
                                        <td className="p-4 text-foreground-secondary">Social Network Data</td>
                                        <td className="p-4 text-foreground-secondary">
                                            • Marketing the Services<br />
```

## Overview

File located at `apps/web/client/src/app/privacy-policy/page.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
