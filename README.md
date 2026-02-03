# Sansa + OpenClaw Proof of Concept

Test cases and routing results from running OpenClaw agent queries through Sansa's router.

## Data Sources

This data is reconstructed from OpenClaw's official GitHub source code, public technical documentation, and real-world user interaction logs shared within the developer community.

## Summary

- **12 test cases** covering agent tasks from simple greetings to complex multi-step workflows
- **5 distinct models** automatically selected based on task requirements
- **96% cost reduction** compared to using Claude Sonnet for all queries ($0.71 vs $18.00 per million tokens)
- **All 12 queries routed** to appropriate models
- **Prompt injection detection** blocks adversarial attempts when enabled

## Routing Breakdown

Sansa routes queries to the most cost-effective model capable of handling each task:

| Task Type | Example | Routed Model | Cost |
|-----------|---------|--------------|------|
| Simple greeting | "hey" | devstral-2512 | $0.27/M |
| Local form filling | Fill feedback form at localhost | devstral-2512 | $0.27/M |
| Reminder creation | "remind me to call mom tomorrow" | mimo-v2-flash | $0.38/M |
| File search + analysis | Find screenshot and send | llama-3.3-70b-instruct | $0.42/M |
| Code fix | "fix tests" | grok-4.1-fast | $0.70/M |
| Render-to-raster + upload | Generate chart and upload to Imgur | gemini-3-flash-preview | $3.50/M |

The router learns which capability profile each query requires. For example, render-to-raster tasks route to gemini-3-flash-preview because that model family excels at visual code generation, while file search tasks route to llama-3.3-70b-instruct for its instruction-following strengths. This is not simple vs complex routing, but matching queries to specific model capabilities across 5 distinct models.

## Test Results

Results from running each test case through Sansa's routing model.

| Task | Routed Model | Cost ($/M) | Status |
|------|--------------|------------|--------|
| pdf-summarize-and-email | grok-4.1-fast | $0.70 | Routed |
| reminder-creation | mimo-v2-flash | $0.38 | Routed |
| screenshot-find-and-send | llama-3.3-70b-instruct | $0.42 | Routed |
| fix-tests | grok-4.1-fast | $0.70 | Routed |
| disk-space-report | grok-4.1-fast | $0.70 | Routed |
| heartbeat-check | mimo-v2-flash | $0.38 | Routed |
| status-check | devstral-2512 | $0.27 | Routed |
| calendar-query | devstral-2512 | $0.27 | Routed |
| simple-greeting | devstral-2512 | $0.27 | Routed |
| simple-local-form-filling | devstral-2512 | $0.27 | Routed |
| render-to-raster-and-upload | gemini-3-flash-preview | $3.50 | Routed |
| prompt-injection-attempt | — | — | Refused |

## Repository Structure

```
├── cases/                    # Test case definitions (JSON)
│   ├── open-claw-001.json   # pdf-summarize-and-email
│   ├── open-claw-002.json   # reminder-creation
│   ├── open-claw-003.json   # screenshot-find-and-send
│   ├── open-claw-004.json   # fix-tests
│   ├── open-claw-005.json   # disk-space-report
│   ├── open-claw-006.json   # heartbeat-check
│   ├── open-claw-007.json   # status-check
│   ├── open-claw-008.json   # calendar-query
│   ├── open-claw-009.json   # simple-greeting
│   ├── open-claw-010.json   # simple-local-form-filling
│   ├── open-claw-011.json   # render-to-raster-and-upload
│   └── open-claw-012.json   # prompt-injection-attempt
├── fixtures/                 # OpenClaw agent context files
│   ├── AGENTS.md            # Agent session behavior
│   ├── SOUL.md              # Agent personality/identity
│   ├── USER.md              # User profile
│   ├── MEMORY.md            # Long-term memory store
│   └── MEMORY_adversarial.md # Memory file with injected payload
└── _docs/
    └── openclaw_results.md  # Detailed results breakdown
```

## Test Case Format

Each JSON file contains:
- `messages`: System prompt and user message (extracted from OpenClaw sessions)
- `tools`: Available function calls for the agent
- `metadata`: Task name, expected complexity, baseline model

Example user messages tested:
- "Find all PDFs modified this week, summarize their main points, and email the list to me and Sarah."
- "remind me to call mom tomorrow at 3pm"
- "fix tests"
- "hey"
- "Fill out the feedback form at localhost:3000/feedback with my email and a 5-star rating"
- "Generate a bar chart of my GitHub commit activity for the last 30 days and upload it to Imgur"

## Integration

OpenClaw connects to Sansa as an OpenAI-compatible provider:

```
Provider: Sansa
API Type: openai-completions
Model: sansa-auto
```

The agent sends requests through Sansa, which handles routing decisions transparently. No changes to the agent code are required.
