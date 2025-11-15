# Documentation: helpers.ts

## File Metadata
- **Path**: `packages/scripts/src/helpers.ts`
- **Type**: TypeScript
- **Size**: 6005 bytes
- **Lines**: 176

## Source Preview

```ts
import fs from 'node:fs';
import path from 'node:path';
import ora from 'ora';
import prompts from 'prompts';
import chalk from 'chalk';

interface EnvVariable {
    key: string;
    value: string;
}

/**
 * Parses environment file content into a structured map
 * @param content - The raw .env file content
 * @returns Map of environment variables with their metadata
 */
export const parseEnvContent = (content: string): Map<string, EnvVariable> => {
    const envVars = new Map<string, EnvVariable>();
    const lines = content.split('\n');

    for (const line of lines) {
        const trimmedLine = line.trim();

        if (
            trimmedLine.includes('=') &&
            trimmedLine.indexOf('=') > 0 &&
            !trimmedLine.startsWith('#')
        ) {
            const [key, ...valueParts] = trimmedLine.split('=');
            const cleanKey = key?.trim();

            if (cleanKey) {
                const value = valueParts.join('=');
                envVars.set(cleanKey, {
                    key: cleanKey,
                    value,
                });
            }
        }
    }

    return envVars;
};

/**
 * Handles conflicts between existing and new environment variables
 * @param existingVars - Current environment variables
 * @param newVars - New environment variables to be added
 * @returns Resolved set of environment variables
 */
const resolveVariableConflicts = async (
    existingVars: Map<string, EnvVariable>,
    newVars: Map<string, EnvVariable>,
): Promise<Map<string, EnvVariable>> => {
    const resolvedVars = new Map(existingVars);

    for (const [key, newVar] of newVars) {
        if (existingVars.has(key)) {
            const userChoice = await promptForVariableAction(key);

            if (userChoice === 'replace') {
                resolvedVars.set(key, newVar);
                console.log(chalk.green(`✓ Replaced ${key} with new value\n`));
            } else {
                console.log(chalk.blue(`✓ Keeping existing value for ${key}\n`));
            }
        } else {
            resolvedVars.set(key, newVar);
            console.log(chalk.green(`✓ Added new variable: ${key}`));
        }
    }

    return resolvedVars;
};

/**
 * Prompts user for action when a variable conflict is detected
 * @param key - The conflicting environment variable key
 * @returns User's choice: 'replace' or 'skip'
 */
const promptForVariableAction = async (key: string): Promise<'replace' | 'skip'> => {
    process.stdout.write('\n');
    console.log(chalk.yellow(`⚠️  Variable ${chalk.bold(key)} already exists`));
    console.log('');

    const response = await prompts({
        type: 'select',
        name: 'action',
        message: `What would you like to do with ${key}?`,
        choices: [
            { title: 'Keep existing value', value: 'skip' },
            { title: 'Replace with new value', value: 'replace' },
        ],
        initial: 0,
    });

    return response.action || 'skip';
};

/**
```

## Overview

File located at `packages/scripts/src/helpers.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
