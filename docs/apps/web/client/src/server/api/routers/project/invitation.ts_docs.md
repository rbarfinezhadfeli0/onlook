# Documentation: invitation.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/project/invitation.ts`
- **Type**: TypeScript
- **Size**: 10335 bytes
- **Lines**: 297

## Source Preview

```ts
import { env } from '@/env';
import {
    authUsers,
    createDefaultUserCanvas,
    projectInvitationInsertSchema,
    projectInvitations,
    fromDbUser,
    userCanvases,
    userProjects,
    users,
} from '@onlook/db';
import { constructInvitationLink, getResendClient, sendInvitationEmail } from '@onlook/email';
import { ProjectRole } from '@onlook/models';
import { isFreeEmail } from '@onlook/utility';
import { TRPCError } from '@trpc/server';
import { addDays, isAfter } from 'date-fns';
import { and, eq, ilike, isNull } from 'drizzle-orm';
import { v4 as uuidv4 } from 'uuid';
import { z } from 'zod';
import { createTRPCRouter, protectedProcedure } from '../../trpc';

export const invitationRouter = createTRPCRouter({
    get: protectedProcedure.input(z.object({ id: z.string() })).query(async ({ ctx, input }) => {
        const invitation = await ctx.db.query.projectInvitations.findFirst({
            where: eq(projectInvitations.id, input.id),
            with: {
                inviter: true,
            },
        });

        if (!invitation) {
            throw new TRPCError({
                code: 'NOT_FOUND',
                message: 'Invitation not found',
            });
        }

        if (!invitation.inviter) {
            throw new TRPCError({
                code: 'NOT_FOUND',
                message: 'Inviter not found',
            });
        }

        return {
            ...invitation,
            // @ts-expect-error - Drizzle is not typed correctly
            inviter: fromDbUser(invitation.inviter),
        };
    }),
    getWithoutToken: protectedProcedure.input(z.object({ id: z.string() })).query(async ({ ctx, input }) => {
        const invitation = await ctx.db.query.projectInvitations.findFirst({
            where: eq(projectInvitations.id, input.id),
            with: {
                inviter: true,
            },
        });

        if (!invitation) {
            throw new TRPCError({
                code: 'NOT_FOUND',
                message: 'Invitation not found',
            });
        }

        if (!invitation.inviter) {
            throw new TRPCError({
                code: 'NOT_FOUND',
                message: 'Inviter not found',
            });
        }

        return {
            ...invitation,
            token: null,
            // @ts-expect-error - Drizzle is not typed correctly
            inviter: fromDbUser(invitation.inviter),
        };
    }),
    list: protectedProcedure
        .input(
            z.object({
                projectId: z.string(),
            }),
        )
        .query(async ({ ctx, input }) => {
            const invitations = await ctx.db.query.projectInvitations.findMany({
                where: eq(projectInvitations.projectId, input.projectId),
            });

            return invitations;
        }),
    create: protectedProcedure
        .input(
            projectInvitationInsertSchema.pick({
                projectId: true,
                inviteeEmail: true,
                role: true,
            }),
        )
```

## Overview

File located at `apps/web/client/src/server/api/routers/project/invitation.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
