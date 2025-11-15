# Documentation: api-keys.ts

## File Metadata
- **Path**: `packages/scripts/src/api-keys.ts`
- **Type**: TypeScript
- **Size**: 8527 bytes
- **Lines**: 259

## Source Preview

```ts
import chalk from 'chalk';
import fs from 'node:fs';
import prompts from 'prompts';

interface ApiKeyConfig {
    name: string;
    message: string;
    required: boolean;
    description?: string;
}

const API_KEYS: Record<string, ApiKeyConfig> = {
    CSB_API_KEY: {
        name: 'CSB_API_KEY',
        message: 'Enter your Codesandbox API key:',
        required: true,
    },
    OPENROUTER_API_KEY: {
        name: 'OPENROUTER_API_KEY',
        message: 'Enter your OpenRouter API key:',
        required: true,
    },
};

/**
 * Reads existing API keys from the environment file
 * @param clientEnvPath - Path to the client .env file
 * @returns Object containing existing API key values
 */
const readExistingApiKeys = (clientEnvPath: string): Record<string, string> => {
    const existingKeys: Record<string, string> = {};

    if (!fs.existsSync(clientEnvPath)) {
        return existingKeys;
    }

    try {
        const content = fs.readFileSync(clientEnvPath, 'utf-8');
        const lines = content.split('\n');
        const validApiKeys = new Set(Object.keys(API_KEYS));

        for (const line of lines) {
            const trimmedLine = line.trim();
            if (
                trimmedLine.includes('=') &&
                !trimmedLine.startsWith('#') &&
                trimmedLine.indexOf('=') > 0
            ) {
                const [key, ...valueParts] = trimmedLine.split('=');
                const cleanKey = key?.trim();

                if (cleanKey && validApiKeys.has(cleanKey)) {
                    existingKeys[cleanKey] = valueParts.join('=');
                }
            }
        }
    } catch (err) {
        console.warn(chalk.yellow(`Warning: Could not read existing .env file: ${err}`));
    }

    return existingKeys;
};

export const promptAndWriteApiKeys = async (clientEnvPath: string) => {
    const existingKeys = readExistingApiKeys(clientEnvPath);
    const responses = await promptForApiKeys(existingKeys);
    const envContent = generateEnvContent(responses);

    // Since we already handled existing key conflicts in promptForApiKeys,
    // we need to manually update the file to avoid duplicate prompting
    await writeApiKeysToFile(clientEnvPath, envContent);
};

/**
 * Writes API keys to file, removing old API key sections
 * @param filePath - Path to the .env file
 * @param newContent - New API key content to write
 */
const writeApiKeysToFile = async (filePath: string, newContent: string): Promise<void> => {
    try {
        const existingContent = fs.existsSync(filePath) ? fs.readFileSync(filePath, 'utf-8') : '';
        const filteredContent = removeOldApiKeyEntries(existingContent);

        ensureDirectoryExists(filePath);

        // Only add newline separator if filtered content exists and doesn't end with newline
        const separator = filteredContent && !filteredContent.endsWith('\n') ? '\n' : '';
        const finalContent = filteredContent + separator + newContent;
        fs.writeFileSync(filePath, finalContent);

        console.log(chalk.green('✅ API keys updated successfully!'));
    } catch (err) {
        console.error(chalk.red('Failed to write API keys:'), err);
        throw err;
    }
};

/**
 * Removes old API key entries from existing content
 * @param content - Existing file content
```

## Overview

File located at `packages/scripts/src/api-keys.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
