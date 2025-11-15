# Documentation: tasks.json

## File Metadata
- **Path**: `.vscode/tasks.json`
- **Type**: JSON
- **Size**: 1025 bytes
- **Lines**: 29

## Source Preview

```json
{
    // See https://go.microsoft.com/fwlink/?LinkId=733558 
    // for the documentation about the tasks.json format
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Before Debug",
            "type": "shell",
            "command": "node .vscode/.debug.script.mjs",
            "isBackground": true,
            "problemMatcher": {
                "owner": "typescript",
                "fileLocation": "relative",
                "pattern": {
                    "regexp": "^([a-zA-Z]\\:\/?([\\w\\-]\/?)+\\.\\w+):(\\d+):(\\d+): (ERROR|WARNING)\\: (.*)$",
                    "file": 1,
                    "line": 3,
                    "column": 4,
                    "code": 5,
                    "message": 6
                },
                "background": {
                    "activeOnStart": true,
                    "beginsPattern": "^.*VITE v.*  ready in \\d* ms.*$",
                    "endsPattern": "^.*\\[startup\\] Electron App.*$"
                }
            }
        }
    ]
}
```

## Overview

File located at `.vscode/tasks.json` in the Onlook repository.

---
**Generated**: 2025-11-15
