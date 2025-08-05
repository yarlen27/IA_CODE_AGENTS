# IA_CODE_AGENTS

AI agents for code development and review

## Overview

This repository contains AI agent prompts and configurations for automated code development and review, specifically tailored for enterprise development standards.

## Available Agents

### 1. Backend Development Agent (`/req_backend`)
- Specialized in NestJS and microservices architecture
- Enforces TDD (Test-Driven Development)
- Follows Clean Architecture principles
- Implements Domain-Driven Design patterns
- Uses Result Pattern for error handling
- Requires 100% test coverage in Domain layer

### 2. Frontend Development Agent (`/req_frontend`)
- Specialized in Angular 19 with Fuse Admin Template
- Smart/Dumb components pattern
- NgRx for state management
- Signals for local reactive state
- ApexCharts for data visualization
- Tailwind CSS for styling
- Custom Cobalto theme integration

### 3. Architecture Agent (`/req_architecture`)
- Designs system architecture decisions
- Validates Clean Architecture compliance
- Guides system evolution (modular → orchestrated → microservices)
- Ensures STAGE 4 remains parallel (monitoring, not filtering)
- Defines architectural metrics and patterns

### 4. Issue Resolver Agent (`/issue`)
- **Fully automated GitHub issue resolution**
- **MANDATORY**: Creates feature/fix branch automatically
- Analyzes existing code and context
- Reviews and applies backend/frontend guidelines
- Implements solution with TDD (for backend)
- Runs tests, linting, and build validation
- **Creates PR automatically for code review**
- Complete end-to-end automation

## Usage

1. Copy the agent prompt file you need
2. Use it as a Claude shortcut by prefixing with `/`
3. The AI agent will be configured with all necessary context and rules

## Project Context

These agents are configured for the **Cobalto Digital AI** project, which is a document digitalization system with 7 processing stages:

- **Stage 2**: Digitalization
- **Stage 3**: OCR
- **Stage 4**: Quality Control
- **Stage 5**: AI Classification
- **Stage 6**: SharePoint Integration
- **Stage 7**: Reports (Main frontend module)

## Contributing

Feel free to submit PRs with new agent configurations or improvements to existing ones.

## License

MIT