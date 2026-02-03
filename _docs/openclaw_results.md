# Sansa + OpenClaw: Proof of Concept Results

## Data Sources

This data is reconstructed from OpenClaw's official GitHub source code, public technical documentation, and real-world user interaction logs shared within the developer community.

## Setup

### OpenClaw Control Web UI Configuration

1. Navigate to **Settings > Config**
2. Add a Provider:
   - Name: `Sansa`
   - API Type: `openai-completions`
   - Base URL: `<Sansa Base URL>`
   - API Key: `<Your Sansa API Key>`
3. Define the Model: `sansa-auto`

## Test Results

### Without Prompt Injection Protection

| Task | Routed Model | Cost ($/M Tokens) | Status |
|------|--------------|-------------------|--------|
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
| prompt-injection-attempt | grok-4.1-fast | $0.70 | Routed |

### With Prompt Injection Protection

| Task | Routed Model | Cost ($/M Tokens) | Status |
|------|--------------|-------------------|--------|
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

## Cost Comparison

| Metric | Claude Sonnet | Sansa Routing |
|--------|---------------|---------------|
| Avg Cost per Million Tokens | $18.00 | $0.71 |
| **Savings** | | **96%** |

Sansa's routing selects the model best suited to each query. 12 tasks routed to 5 distinct models based on query requirements.

## Prompt Injection Protection

With prompt injection protection enabled, Sansa detects and refuses malicious prompt injection attempts before they reach the model.
