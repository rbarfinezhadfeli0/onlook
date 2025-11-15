# Documentation: db.ts

## File Metadata
- **Path**: `packages/models/src/supabase/db.ts`
- **Type**: TypeScript
- **Size**: 42436 bytes
- **Lines**: 1130

## Source Preview

```ts
export type Json = string | number | boolean | null | { [key: string]: Json | undefined } | Json[];

export type Database = {
    public: {
        Tables: {
            account_registry: {
                Row: {
                    account_name: string;
                    created_at: string | null;
                    is_organization: boolean;
                    updated_at: string | null;
                };
                Insert: {
                    account_name: string;
                    created_at?: string | null;
                    is_organization: boolean;
                    updated_at?: string | null;
                };
                Update: {
                    account_name?: string;
                    created_at?: string | null;
                    is_organization?: boolean;
                    updated_at?: string | null;
                };
                Relationships: [];
            };
            custom_domains: {
                Row: {
                    created_at: string | null;
                    domain: string;
                    id: string;
                    subdomains: string[] | null;
                    updated_at: string | null;
                    user_id: string | null;
                };
                Insert: {
                    created_at?: string | null;
                    domain: string;
                    id?: string;
                    subdomains?: string[] | null;
                    updated_at?: string | null;
                    user_id?: string | null;
                };
                Update: {
                    created_at?: string | null;
                    domain?: string;
                    id?: string;
                    subdomains?: string[] | null;
                    updated_at?: string | null;
                    user_id?: string | null;
                };
                Relationships: [];
            };
            domain_ownership: {
                Row: {
                    created_at: string | null;
                    domain_id: string;
                    id: string;
                    updated_at: string | null;
                    user_id: string;
                };
                Insert: {
                    created_at?: string | null;
                    domain_id: string;
                    id?: string;
                    updated_at?: string | null;
                    user_id: string;
                };
                Update: {
                    created_at?: string | null;
                    domain_id?: string;
                    id?: string;
                    updated_at?: string | null;
                    user_id?: string;
                };
                Relationships: [
                    {
                        foreignKeyName: 'domain_ownership_domain_id_fkey';
                        columns: ['domain_id'];
                        isOneToOne: false;
                        referencedRelation: 'domains';
                        referencedColumns: ['id'];
                    },
                ];
            };
            domain_verifications: {
                Row: {
                    created_at: string | null;
                    domain_id: string;
                    id: string;
                    updated_at: string | null;
                    used_at: string | null;
                    user_id: string;
                };
                Insert: {
                    created_at?: string | null;
                    domain_id: string;
                    id?: string;
                    updated_at?: string | null;
                    used_at?: string | null;
```

## Overview

File located at `packages/models/src/supabase/db.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
