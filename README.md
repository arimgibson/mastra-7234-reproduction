# Mastra #7234 Reproduction

This is a reproduction of the issue described in [Mastra #7234](https://github.com/mastra-ai/mastra/issues/7234).

## Files Changed from `pnpm create mastra@latest`
- `src/mastra/tools/weather-agent.ts` -- changed model to `openai/gpt-5-nano`
- `src/mastra/tools/weather-tool.ts` -- added `.optional()` language key to input schema, updated description to mention how to use language, added language parameter to the geocoding API call

## Steps to reproduce

1. Run `pnpm install`
2. Run `pnpm dev`
3. Open the Weather Agent in the Mastra dev UI
4. Use the prompt "What's the weather for Boulder CO? DO NOT SPECIFY A LANGUAGE PROPERTY WHEN CALLING THE get-weather TOOL"
5. The agent will return an error

## Expected behavior

When no language key is provided, the agent should not throw a validation error. It should treat location as undefined.

## Actual behavior

The agent throws a validation error when no language key is provided.

Tool arguments from the Mastra dev UI:
```
{
  "location": "Boulder CO"
}
```

Validation error shown in console:
```
WARN [2025-12-09 18:25:04.611 -0700] (Mastra): Tool input validation failed for 'weatherTool'
    toolName: "weatherTool"
    errors: {
      "_errors": [],
      "language": {
        "_errors": [
          "Invalid input: expected string, received undefined"
        ]
      }
    }
    args: {
      "location": "Boulder CO"
    }
```