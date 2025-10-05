# Overview

This is an AI agent application built with Mastra, a TypeScript framework for creating and orchestrating AI agents. The project provides a foundational setup for building conversational AI agents with support for multiple LLM providers, memory management, and workflow orchestration through Inngest.

The application includes a development playground for testing agents and is configured to run on Node.js 20.9.0 or higher with ES module support.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Core Framework
- **Mastra Core**: Central orchestration framework (@mastra/core) that manages agents, tools, and integrations
- **Agent System**: Built on the Agent class from @mastra/core/agent, allowing dynamic configuration of instructions, models, and tools
- **Module System**: ES2022 modules with bundler resolution for modern JavaScript features

## AI/LLM Integration
- **Primary Provider**: OpenAI integration via @ai-sdk/openai (using gpt-4o-mini as default model)
- **Alternative Provider**: OpenRouter support via @openrouter/ai-sdk-provider for accessing multiple LLM providers
- **AI SDK**: Vercel AI SDK (ai package) for standardized LLM interactions and streaming responses

## Memory & Storage
- **Memory System**: @mastra/memory for conversation history and context persistence
- **Database Options**: 
  - PostgreSQL via @mastra/pg (with @types/pg for TypeScript support)
  - LibSQL via @mastra/libsql for embedded/edge databases
- **Data Validation**: Zod for runtime schema validation and type safety

## Workflow Orchestration
- **Event System**: Inngest for reliable workflow execution and event-driven automation
- **Real-time Features**: @inngest/realtime for streaming updates and live interactions
- **Integration**: @mastra/inngest bridges Mastra agents with Inngest workflows

## Development & Tooling
- **Build System**: Mastra CLI for development, building, and deployment
- **TypeScript**: Strict mode enabled with ES2022 target for type safety
- **Runtime**: tsx for fast TypeScript execution during development
- **Code Quality**: Prettier for code formatting

## Logging & Observability
- **Structured Logging**: Pino logger via @mastra/loggers for high-performance JSON logging
- **Telemetry**: OpenTelemetry instrumentation in production builds for distributed tracing

## Server Architecture
- **HTTP Server**: Express-based server (implied by Mastra) running on port 5000 (configurable via PORT env)
- **Playground UI**: Built-in development playground with hot-reload support via SSE
- **Production Mode**: Compiled output in .mastra/output directory with separate package.json

# External Dependencies

## Third-Party Services
- **OpenAI API**: Primary LLM provider requiring OPENAI_API_KEY
- **OpenRouter**: Alternative LLM gateway for accessing multiple AI models
- **Slack API**: @slack/web-api for Slack workspace integrations

## Search & Data Services
- **Exa**: exa-js for semantic web search capabilities

## Model Context Protocol
- **MCP Integration**: @mastra/mcp for connecting to MCP-compatible tools and data sources

## Image Processing
- **Sharp**: High-performance image manipulation library for file handling

## Development Tools
- **Inngest CLI**: inngest-cli for local development and testing of workflows
- **TypeScript Tooling**: ts-node and typescript for development environment

## Configuration
- **Environment Variables**: dotenv for managing API keys and configuration
- **Node Version**: Requires Node.js >=20.9.0 for modern JavaScript features