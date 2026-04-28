# Gemini CLI Configuration

To ensure this agent has access to specific repositories or directories across different sessions, you need to configure them in the `settings.json` file.

## Project-Specific Configuration

Create or edit the `.gemini/settings.json` file in the root of your project directory. Add the paths to the `context.includeDirectories` array.

```json
{
  "context": {
    "includeDirectories": [
      "../ImSor"
    ]
  }
}
```

## Global Configuration

For directories you want accessible in *every* session regardless of the current project, add them to the global settings file at `~/.gemini/settings.json`.

## Notes
- You can include a maximum of 5 directories.
- Paths can be absolute or relative to the project root.
- If you add a directory during an active session using `/directory add <path>`, it will **not** be saved automatically. You must manually update the `settings.json` file to persist the change.
