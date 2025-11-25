# LLM Gateway

Unified gateway for LLM access with standardized APIs, rate limiting, safety controls, and usage tracking.

## Features

- Unified API across multiple LLM providers (AWS Bedrock, OpenAI, Anthropic)
- Rate limiting (RPM/TPM) and budget controls
- Safety guardrails and content filtering
- Usage metering and cost tracking
- Streaming support with cancellation
- Comprehensive observability

## Getting Started

```bash
# Install dependencies
npm install

# Configure environment variables
cp .env.example .env

# Run in development mode
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## Architecture

See `system_design.md` for detailed architecture and design documentation.
