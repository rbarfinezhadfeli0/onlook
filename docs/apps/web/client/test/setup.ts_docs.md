# setup.ts

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/test/setup.ts`
- **Extension**: .ts
- **Size**: 4,036 characters, 403 words, 125 lines
- **Language**: typescript

## Original Source

```typescript
// Global test setup file that mocks common dependencies
// This file should be preloaded before all tests to ensure mocks are set up properly
import { mock } from 'bun:test';

console.log('🔧 Setting up test mocks...');

// Create comprehensive mock functions
const createMockMutation = (returnValue?: any) => ({
    mutate: mock(async (params?: any) => {
        // console.log('Mock TRPC mutation called with:', params);
        return returnValue || true;
    })
});

const createMockQuery = (returnValue?: any) => ({
    query: mock(async (params?: any) => {
        // console.log('Mock TRPC query called with:', params);
        return returnValue || null;
    })
});

// Mock TRPC client to prevent network calls during tests - must be first
mock.module('@/trpc/client', () => ({
    api: {
        branch: {
            fork: createMockMutation({
                branch: {
                    id: 'mock-branch-id',
                    name: 'Mock Branch',
                    projectId: 'mock-project-id',
                    description: 'Mock forked branch',
                    createdAt: new Date(),
                    updatedAt: new Date(),
                    isDefault: false,
                    git: null,
                    sandbox: { id: 'mock-sandbox-id' }
                },
                frames: []
            }),
            update: createMockMutation(true),
            delete: createMockMutation(true),
            list: createMockQuery([]),
            get: createMockQuery({
                id: 'mock-branch-id',
                name: 'Mock Branch',
                projectId: 'mock-project',
                description: 'Mock branch',
                createdAt: new Date(),
                updatedAt: new Date(),
                isDefault: false,
                git: null,
                sandbox: { id: 'mock-sandbox-id' }
            })
        },
        project: {
            get: createMockQuery({
                id: 'mock-project-id',
                name: 'Mock Project',
                createdAt: new Date(),
                updatedAt: new Date()
            })
        },
        sandbox: {
            init: createMockMutation({
                id: 'mock-sandbox-id',
                status: 'ready'
            }),
            status: createMockQuery({ status: 'ready' }),
            start: createMockMutation({
                id: 'mock-sandbox-id',
                status: 'ready',
                url: 'http://localhost:3000'
            }),
            stop: createMockMutation(true),
            restart: createMockMutation({
                id: 'mock-sandbox-id',
                status: 'ready',
                url: 'http://localhost:3000'
            }),
            hibernate: createMockMutation(true)
        }
    }
}));

// Also mock the TRPC React Query hooks
mock.module('@trpc/react-query', () => ({
    createTRPCReact: mock(() => ({
        useQuery: mock(() => ({ data: null, isLoading: false, error: null })),
        useMutation: mock(() => ({ 
            mutate: mock(() => {}), 
            mutateAsync: mock(async () => true),
            isLoading: false, 
            error: null 
        }))
    }))
}));

// Mock toast to avoid UI dependencies
mock.module('@onlook/ui/sonner', () => ({
    toast: {
        success: mock(() => {}),
        error: mock(() => {}),
        info: mock(() => {}),
        warning: mock(() => {}),
        promise: mock(() => {})
    }
}));

// Mock MobX to avoid strict mode issues in tests
mock.module('mobx', () => ({
    makeAutoObservable: mock(() => {}),
    reaction: mock(() => () => {}),
    runInAction: mock((fn: any) => fn()),
    action: mock((fn: any) => fn),
    observable: mock((obj: any) => obj),
    computed: mock((fn: any) => ({ get: fn }))
}));

// Mock localforage to avoid browser storage dependencies
mock.module('localforage', () => ({
    getItem: mock(async () => null),
    setItem: mock(async () => undefined),
    removeItem: mock(async () => undefined),
    clear: mock(async () => undefined)
}));
```

## High-Level Overview

This file is located at `apps/web/client/test/setup.ts` in the repository structure.

This appears to be a test file.

## Detailed Walkthrough

### Functions/Methods

- `createMockMutation`
- `createMockQuery`

### Dependencies/Imports

- `bun:test`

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
