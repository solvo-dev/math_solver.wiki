<!-- 99b08378-7224-4433-b4aa-4892583ef973 41a3cd5c-5ab3-4e46-ad3c-89d6d0da9656 -->
# Create Pull Request for Version 3 Refactoring

## Overview

Create a pull request for the refactored Version_3 math solver with improved architecture, src/ layout, and fixed async/timeout issues.

## Current State

- Branch: `feature/version_3_chat_ui`
- Status: Version_3/ directory is untracked
- All refactoring work is complete

## Changes Summary

1. **Architecture Refactoring**: Separated concerns into services/, ui/, tools/ modules
2. **src/ Layout**: Moved all code to src/math_solver/ following Python best practices
3. **Dependency Injection**: Applied SOLID principles throughout
4. **Async Fixes**: Fixed signal timeout issues for async contexts
5. **Connection Management**: Improved Ollama client with reconnection logic
6. **Error Handling**: Enhanced error logging and visibility

## Steps Required

### 1. Stage All Changes

- Add Version_3/ directory to git
- Review what will be committed

### 2. Create Commit

- Write descriptive commit message covering all major changes
- Include key improvements: architecture, src layout, async fixes, connection management

### 3. Push to Remote

- Push the commit to origin/feature/version_3_chat_ui

### 4. Create Pull Request

- Use git commands or provide instructions for creating PR via GitHub/GitLab UI
- Include comprehensive PR description

## Implementation Steps

1. Stage all Version_3 files
2. Create commit with descriptive message
3. Push to remote branch
4. Provide PR creation instructions or use git/GitHub CLI if available

### To-dos

- [ ] Create services module with ChatbotService
- [ ] Create UI module with formatters, handlers, and components
- [ ] Refactor main.py to use dependency injection
- [ ] Remove global state
- [ ] Improve error handling
- [ ] Add proper type hints
- [ ] Update imports
- [ ] Extract configuration to config.py
- [ ] Extract models to models.py
- [ ] Extract Ollama client to ollama_client.py
- [ ] Extract math evaluators to math_evaluators.py
- [ ] Extract detection logic to tool_detector.py
- [ ] Create tool base class and implementations
- [ ] Refactor chatbot to use dependency injection
- [ ] Update imports in main.py
- [ ] Add custom exceptions
- [ ] Improve type hints throughout
- [ ] Add Basic Arithmetic Evaluator Function
- [ ] Improve Basic Arithmetic Detection
- [ ] Add Basic Arithmetic Tool Type
- [ ] Create Safe Arithmetic Evaluator
- [ ] Remove LaTeX/MathJax Support from main.py
- [ ] Remove MCP Integration from chatbot.py
- [ ] Simplify UI in main.py
- [ ] Simplify System Prompt in chatbot.py
- [ ] Update Requirements to remove MCP dependencies
- [ ] Clean up unused MCP files