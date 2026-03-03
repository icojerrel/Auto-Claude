# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Auto Claude is a multi-agent autonomous coding framework that builds software through coordinated AI agent sessions. It uses the Claude Agent SDK to run agents in isolated workspaces with security controls.

**Current version:** 2.7.2

**CRITICAL: All AI interactions use the Claude Agent SDK (`claude-agent-sdk` package), NOT the Anthropic API directly.**

## Project Structure

```
Auto-Claude/
├── apps/
│   ├── backend/                   # Python backend/CLI - ALL agent logic lives here
│   │   ├── core/                  # Client, auth infrastructure
│   │   ├── agents/                # Agent implementations + session management
│   │   │   └── tools_pkg/         # Custom MCP tools (auto-claude server)
│   │   ├── security/              # Multi-layer security system (package)
│   │   ├── spec/                  # Spec creation pipeline
│   │   │   ├── pipeline/          # Phase orchestrator and agent runner
│   │   │   └── validate_pkg/      # Spec validation and auto-fix
│   │   ├── implementation_plan/   # Task planning data model
│   │   ├── qa/                    # QA review and fix agents
│   │   ├── merge/                 # AI-powered merge conflict resolution
│   │   ├── review/                # Change review system
│   │   ├── runners/               # Specialized runners (GitHub, GitLab, roadmap, ideation)
│   │   ├── integrations/          # Graphiti memory, Linear, GitHub integrations
│   │   ├── cli/                   # CLI command modules
│   │   ├── context/               # Project context building
│   │   ├── analysis/              # Code analysis and detection
│   │   ├── memory/                # File-based memory fallback
│   │   ├── prompts/               # Agent system prompts (markdown files)
│   │   └── task_logger/           # Persistent task logging
│   └── frontend/                  # Electron desktop UI (React/TypeScript)
│       └── src/
│           ├── main/              # Main process (Node.js, IPC handlers, services)
│           ├── renderer/          # React UI (components, hooks, stores, pages)
│           ├── preload/           # Secure IPC bridge
│           └── shared/            # i18n, types, utilities, constants
├── guides/                        # User and developer documentation
├── tests/                         # Comprehensive Python test suite (60+ modules)
├── scripts/                       # Build and utility scripts
├── .github/workflows/             # CI/CD pipelines (16 workflows)
├── .design-system/                # Design system and component library
├── CLAUDE.md                      # This file
├── CONTRIBUTING.md                # Contribution guidelines
├── README.md                      # Main project documentation
├── RELEASE.md                     # Release process documentation
├── package.json                   # Root npm workspace
└── ruff.toml                      # Python linter configuration
```

**When working with AI/LLM code:**
- Look in `apps/backend/core/client.py` for the Claude SDK client setup
- Reference `apps/backend/agents/` for working agent implementations
- Check `apps/backend/spec/` for spec creation pipeline examples
- NEVER use `anthropic.Anthropic()` directly - always use `create_client()` from `core.client`

**Frontend (Electron Desktop App):**
- Built with Electron, React 19, TypeScript 5.9
- AI agents can perform E2E testing using the Electron MCP server
- When bug fixing or implementing features, use the Electron MCP server for automated testing
- See "End-to-End Testing" section below for details

## Commands

### Setup

**Requirements:**
- Python 3.12+ (required for backend)
- Node.js (for frontend)

```bash
# Install all dependencies from root
npm run install:all

# Or install separately:
# Backend (from apps/backend/)
cd apps/backend && uv venv && uv pip install -r requirements.txt

# Frontend (from apps/frontend/)
cd apps/frontend && npm install

# Set up OAuth token
claude setup-token
# Add to apps/backend/.env: CLAUDE_CODE_OAUTH_TOKEN=your-token
```

### Creating and Running Specs
```bash
cd apps/backend

# Create a spec interactively
python spec_runner.py --interactive

# Create spec from task description
python spec_runner.py --task "Add user authentication"

# Force complexity level (simple/standard/complex)
python spec_runner.py --task "Fix button" --complexity simple

# Run autonomous build
python run.py --spec 001

# List all specs
python run.py --list
```

### Workspace Management
```bash
cd apps/backend

# Review changes in isolated worktree
python run.py --spec 001 --review

# Merge completed build into project
python run.py --spec 001 --merge

# Discard build
python run.py --spec 001 --discard
```

### QA Validation
```bash
cd apps/backend

# Run QA manually
python run.py --spec 001 --qa

# Check QA status
python run.py --spec 001 --qa-status
```

### Follow-up Work
```bash
cd apps/backend

# Add new tasks to a completed spec
python run.py --spec 001 --followup "Add password reset feature"
```

### Testing
```bash
# Install test dependencies (required first time)
cd apps/backend && uv pip install -r ../../tests/requirements-test.txt

# Run all tests (use virtual environment pytest)
apps/backend/.venv/bin/pytest tests/ -v

# Run single test file
apps/backend/.venv/bin/pytest tests/test_security.py -v

# Run specific test
apps/backend/.venv/bin/pytest tests/test_security.py::test_bash_command_validation -v

# Skip slow tests
apps/backend/.venv/bin/pytest tests/ -m "not slow"

# Or from root
npm run test:backend
```

### Spec Validation
```bash
python apps/backend/spec/validate_spec.py --spec-dir .auto-claude/specs/001-feature --checkpoint all
```

### Releases
```bash
# 1. Bump version on your branch (creates commit, no tag)
node scripts/bump-version.js patch   # 2.7.2 -> 2.7.3
node scripts/bump-version.js minor   # 2.7.2 -> 2.8.0
node scripts/bump-version.js major   # 2.7.2 -> 3.0.0

# 2. Push and create PR to develop
git push origin your-branch
gh pr create --base develop

# 3. After merge to main → GitHub Actions automatically:
#    - Creates tag
#    - Builds all platforms
#    - Creates release with changelog
#    - Updates README
```

See [RELEASE.md](RELEASE.md) for detailed release process documentation.

## Architecture

### Core Pipeline

**Spec Creation (runners/spec_runner.py → spec/)** - Dynamic 3-8 phase pipeline based on task complexity:
- SIMPLE (3 phases): Discovery → Quick Spec → Validate
- STANDARD (6-7 phases): Discovery → Requirements → [Research] → Context → Spec → Plan → Validate
- COMPLEX (8 phases): Full pipeline with Research and Self-Critique phases

**Implementation (run.py → agents/)** - Multi-session autonomous build:
1. Planner Agent creates subtask-based implementation plan
2. Coder Agent implements subtasks (can spawn subagents for parallel work)
3. QA Reviewer validates acceptance criteria (can perform E2E testing via Electron MCP for frontend changes)
4. QA Fixer resolves issues in a loop (with E2E testing to verify fixes)

### Key Components (apps/backend/)

**Core Infrastructure:**
- **core/client.py** - Claude Agent SDK client factory with caching (5-min TTL), security hooks, and tool permissions
- **core/auth.py** - OAuth token management for Claude SDK authentication
- **agents/session.py** - Session management, auto-continue logic, memory updates
- **agents/coder.py** - Autonomous coder agent with recovery management
- **agents/planner.py** - Follow-up planner agent
- **agents/memory_manager.py** - Dual-layer memory (Graphiti primary, file-based fallback)

**Security System (`security/` package):**
- **security/hooks.py** - Pre-tool-use hooks validating bash commands
- **security/parser.py** - Command parsing and extraction
- **security/validator.py** - Additional validation for sensitive commands
- **security/profile.py** - Security profile management and caching
- **security/filesystem_validators.py** - Filesystem operation validation
- **security/database_validators.py** - Database command validation
- **security/git_validators.py** - Git operation validation
- **security/tool_input_validator.py** - Tool input sanitization

**Custom MCP Tools (`agents/tools_pkg/`):**
- **models.py** - `AGENT_CONFIGS` - centralized tool/MCP configuration per agent type
- **registry.py** - Creates the `auto-claude` MCP server
- **permissions.py** - Per-agent tool permission enforcement
- **tools/** - Individual tool implementations:
  - `update_subtask_status` - Update task status in implementation plan
  - `get_build_progress` - Get overall build progress
  - `record_discovery` - Store findings for cross-session access
  - `record_gotcha` - Store gotchas for learning
  - `get_session_context` - Retrieve session context from memory
  - `update_qa_status` - Update QA state

**Spec Pipeline (`spec/`):**
- **pipeline/orchestrator.py** - Manages entire spec creation flow
- **pipeline/agent_runner.py** - Runs spec creation agents
- **complexity.py** - AI-based complexity assessment
- **discovery.py** - Codebase discovery phase
- **requirements.py** - Requirements gathering phase
- **context.py** - Context building phase
- **writer.py** - Spec document writing
- **critique.py** - Self-critique phase
- **validate_pkg/spec_validator.py** - Main validation orchestrator
- **validate_pkg/auto_fix.py** - Automatic error correction

**Implementation Planning (`implementation_plan/`):**
- **plan.py** - `ImplementationPlan` class: phases, subtasks, status tracking
- **phase.py** - Phase data model
- **subtask.py** - Subtask data model with dependencies and success criteria
- **enums.py** - Status enums (pending, in_progress, complete)
- **verification.py** - Plan verification utilities

**QA System (`qa/`):**
- **loop.py** - QA loop orchestration (reviewer → fixer loop)
- **reviewer.py** - Validates acceptance criteria
- **fixer.py** - Issue resolution agent
- **report.py** - QA report generation
- **criteria.py** - Success criteria evaluation

**AI-Powered Merge Resolution (`merge/`):**
- **orchestrator.py** - Main merge pipeline
- **conflict_detector.py** - Detects merge conflicts
- **ai_resolver/** - AI-based conflict resolution strategies
- **auto_merger/** - Automatic merge strategies
- **semantic_analyzer.py** - Semantic analysis of conflicting changes
- **timeline_tracker.py** - File evolution tracking for context-aware resolution
- **compatibility_rules.py** - Framework/language compatibility rules

**Change Review System (`review/`):**
- **reviewer.py** - Reviews changes in worktrees before merge
- **diff_analyzer.py** - Analyzes code diffs
- **formatters.py** - Diff output formatting
- **state.py** - Review state persistence

**Specialized Runners (`runners/`):**
- **github/** - GitHub Issues & PRs automation
- **gitlab/** - GitLab Issues & MRs automation
- **ai_analyzer_runner.py** - AI-powered code analysis
- **ideation_runner.py** - Feature ideation from codebase analysis
- **roadmap_runner.py** - Feature roadmap generation
- **spec_runner.py** - Spec creation entry point
- **insights_runner.py** - Codebase insight extraction

**Memory & Context:**
- **integrations/graphiti/** - Graphiti memory system (primary)
  - `memory.py` - `GraphitiMemory` class
  - `queries_pkg/graphiti.py` - Main GraphitiMemory API
  - `queries_pkg/client.py` - LadybugDB client wrapper
  - `queries_pkg/queries.py` - Graph query operations
  - `queries_pkg/search.py` - Semantic search logic
  - `queries_pkg/schema.py` - Graph schema definitions
  - `providers_pkg/` - Multi-provider support (OpenAI, Anthropic, Azure, Ollama, Google AI)
- **graphiti_config.py** - Configuration and validation for Graphiti integration
- **graphiti_providers.py** - Multi-provider factory
- **memory/** - File-based memory (zero-dependency fallback)
- **agents/memory_manager.py** - Session memory orchestration

**Workspace & Project:**
- **worktree.py** - Git worktree isolation for safe feature development
- **workspace.py** - Workspace management utilities
- **project_analyzer.py** - Facade re-exporting `project/` package for stack detection
- **context/main.py** - Project context discovery (structure, tech stack, services)
- **analysis/** - Language-specific analyzers, port detection, framework identification

**CLI Interface (`cli/`):**
- **main.py** - Command router and entry point
- **spec_commands.py** - List, delete specs
- **build_commands.py** - Run, continue, resume builds
- **workspace_commands.py** - Merge, review, discard worktrees
- **qa_commands.py** - Run QA validation
- **followup_commands.py** - Add tasks to completed specs
- **batch_commands.py** - Batch operations
- **utils.py** - Shared CLI utilities

**Integrations:**
- **linear_updater.py** - Optional Linear integration for progress tracking
- **linear_integration.py** - Linear integration orchestration
- **runners/github/** - GitHub Issues & PRs automation
- **runners/gitlab/** - GitLab Issues & MRs automation
- **Electron MCP** - E2E testing integration for QA agents (Chrome DevTools Protocol)
  - Enabled with `ELECTRON_MCP_ENABLED=true` in `.env`
  - Allows QA agents to interact with running Electron app
  - See "End-to-End Testing" section for details

### Agent Prompts (apps/backend/prompts/)

| Prompt | Purpose |
|--------|---------|
| planner.md | Creates implementation plan with subtasks |
| coder.md | Implements individual subtasks |
| coder_recovery.md | Recovers from stuck/failed subtasks |
| followup_planner.md | Plans follow-up work for completed specs |
| qa_reviewer.md | Validates acceptance criteria |
| qa_fixer.md | Fixes QA-reported issues |
| spec_gatherer.md | Collects user requirements |
| spec_researcher.md | Validates external integrations |
| spec_writer.md | Creates spec.md document |
| spec_quick.md | Quick spec for simple tasks |
| spec_critic.md | Self-critique using extended thinking |
| complexity_assessor.md | AI-based complexity assessment |
| insight_extractor.md | Extracts insights from sessions |
| competitor_analysis.md | Competitor analysis for roadmap |
| ideation_*.md | Feature ideation (security, performance, UX, docs, etc.) |
| roadmap_discovery.md | Roadmap discovery phase |
| roadmap_features.md | Feature planning phase |
| validation_fixer.md | Fixes validation errors |

### Spec Directory Structure

Each spec in `.auto-claude/specs/XXX-name/` contains:
- `spec.md` - Feature specification
- `requirements.json` - Structured user requirements
- `context.json` - Discovered codebase context
- `implementation_plan.json` - Subtask-based plan with status tracking
- `qa_report.md` - QA validation results
- `QA_FIX_REQUEST.md` - Issues to fix (when rejected)
- `graphiti/` - Knowledge graph data for this spec

### Branching & Worktree Strategy

Auto Claude uses git worktrees for isolated builds. All branches stay LOCAL until user explicitly pushes:

```
main (user's branch)
└── auto-claude/{spec-name}  ← spec branch (isolated worktree)
```

**Key principles:**
- ONE branch per spec (`auto-claude/{spec-name}`)
- Parallel work uses subagents (agent decides when to spawn)
- NO automatic pushes to GitHub - user controls when to push
- User reviews in spec worktree (`.worktrees/{spec-name}/`)
- Final merge: spec branch → main (after user approval)

**Workflow:**
1. Build runs in isolated worktree on spec branch
2. Agent implements subtasks (can spawn subagents for parallel work)
3. User tests feature in `.worktrees/{spec-name}/`
4. User runs `--merge` to add to their project
5. User pushes to remote when ready

### Contributing to Upstream

**CRITICAL: When submitting PRs to AndyMik90/Auto-Claude, always target the `develop` branch, NOT `main`.**

**Correct workflow for contributions:**
1. Fetch upstream: `git fetch upstream`
2. Create feature branch from upstream/develop: `git checkout -b fix/my-fix upstream/develop`
3. Make changes and commit with sign-off: `git commit -s -m "fix: description"`
4. Push to your fork: `git push origin fix/my-fix`
5. Create PR targeting `develop`: `gh pr create --repo AndyMik90/Auto-Claude --base develop`

**Verify before PR:**
```bash
# Ensure only your commits are included
git log --oneline upstream/develop..HEAD
```

### Security Model

Five-layer defense-in-depth:
1. **OS Sandbox** - Bash commands run in isolation
2. **Filesystem Permissions** - Operations restricted to project directory
3. **Command Allowlist** - Dynamic allowlist from project stack analysis (`security/profile.py`)
4. **Tool Filtering** - Agents see only their permitted tools (`agents/tools_pkg/permissions.py`)
5. **Input Validation** - Tool inputs sanitized before execution (`security/tool_input_validator.py`)

Security profile cached in `.auto-claude-security.json`.

**Security validators:**
- `filesystem_validators.py` - Path traversal, dangerous rm operations
- `database_validators.py` - SQL injection, destructive DB commands
- `git_validators.py` - Force pushes, dangerous git operations
- `process_validators.py` - Dangerous process management commands
- `scan_secrets.py` - Detect secrets before commit

### Claude Agent SDK Integration

**CRITICAL: Auto Claude uses the Claude Agent SDK for ALL AI interactions. Never use the Anthropic API directly.**

**Client Location:** `apps/backend/core/client.py`

The `create_client()` function creates a configured `ClaudeSDKClient` instance with:
- Multi-layered security (sandbox, permissions, security hooks)
- Agent-specific tool permissions (planner, coder, qa_reviewer, qa_fixer)
- Dynamic MCP server integration based on project capabilities
- Extended thinking token budget control
- Project index + capabilities caching (5-minute TTL, thread-safe)

**Example usage in agents:**
```python
from core.client import create_client

# Create SDK client (NOT raw Anthropic API client)
client = create_client(
    project_dir=project_dir,
    spec_dir=spec_dir,
    model="claude-sonnet-4-6",  # Use latest capable model
    agent_type="coder",
    max_thinking_tokens=None  # or 5000/10000/16000
)

# Run agent session
response = client.create_agent_session(
    name="coder-agent-session",
    starting_message="Implement the authentication feature"
)
```

**Why use the SDK:**
- Pre-configured security (sandbox, allowlists, hooks)
- Automatic MCP server integration (Context7, Linear, Graphiti, Electron, Puppeteer)
- Tool permissions based on agent role
- Session management and recovery
- Unified API across all agent types

**MCP Servers (only started when required):**
- `context7` - Documentation search
- `electron` - Desktop automation (E2E testing, QA agents only)
- `puppeteer` - Web automation
- `linear` - Project management
- `graphiti-memory` - Knowledge graph access
- `auto-claude` - Custom framework tools (always active)

**Where to find working examples:**
- `apps/backend/agents/planner.py` - Planner agent
- `apps/backend/agents/coder.py` - Coder agent
- `apps/backend/qa/reviewer.py` - QA reviewer
- `apps/backend/qa/fixer.py` - QA fixer
- `apps/backend/spec/` - Spec creation pipeline

### Memory System

**Graphiti Memory (Primary)** - `integrations/graphiti/`

Auto Claude uses Graphiti as its primary memory system with embedded LadybugDB (no Docker required):

- **Graph database with semantic search** - Knowledge graph for cross-session context
- **Session insights** - Patterns, gotchas, discoveries automatically extracted
- **Multi-provider support:**
  - LLM: OpenAI, Anthropic, Azure OpenAI, Ollama, Google AI (Gemini)
  - Embedders: OpenAI, Voyage AI, Azure OpenAI, Ollama, Google AI
- **Modular architecture:** (`integrations/graphiti/queries_pkg/`)
  - `graphiti.py` - Main GraphitiMemory class
  - `client.py` - LadybugDB client wrapper
  - `queries.py` - Graph query operations
  - `search.py` - Semantic search logic
  - `schema.py` - Graph schema definitions

**Configuration:**
- Set provider credentials in `apps/backend/.env` (see `.env.example`)
- Required env vars: `GRAPHITI_ENABLED=true`, `ANTHROPIC_API_KEY` or other provider keys
- Memory data stored in `.auto-claude/specs/XXX/graphiti/`

**Usage in agents:**
```python
from integrations.graphiti.memory import get_graphiti_memory

memory = get_graphiti_memory(spec_dir, project_dir)
context = memory.get_context_for_session("Implementing feature X")
memory.add_session_insight("Pattern: use React hooks for state")
```

**File-based memory fallback** (`memory/`):
- Zero dependencies, always available
- Session insights stored as JSON
- Used when Graphiti is disabled or unavailable

## Development Guidelines

### Frontend Technology Stack

The frontend is built with:
- **Electron** - Desktop application framework
- **React 19** - UI framework
- **TypeScript 5.9** - Type safety
- **Electron-Vite** - Build tool
- **Tailwind CSS 4** - Styling
- **Radix UI** - Accessible component primitives
- **Zustand** - Global state management
- **xterm.js** - Full-featured terminal emulator
- **react-i18next** - Internationalization
- **dnd-kit** - Drag and drop
- **Playwright** - E2E tests (`apps/frontend/e2e/`)

### Frontend Architecture

**Main Process (`src/main/`):**
- Node.js environment with full system access
- `python-env-manager.ts` - Python runtime management
- `file-watcher.ts` - Monitor file system changes
- `ipc-handlers/` - Handle IPC messages from renderer
- `services/` - Background services (memory, CLI tools)
- `integrations/` - GitHub, GitLab, Linear connectors
- `updater/` - Auto-update handling

**Renderer Process (`src/renderer/`):**
- React application, sandboxed (no direct Node access)
- `components/` - UI component library
- `contexts/` - React context providers
- `hooks/` - Custom React hooks
- `stores/` - Zustand state stores
- `pages/` - Top-level page components

**Preload (`src/preload/`):**
- Secure bridge between main and renderer
- Context isolation enforced
- Only exposes controlled IPC APIs

**Shared (`src/shared/`):**
- `i18n/` - Translation files (English, French)
- `types/` - Shared TypeScript type definitions
- `utils/` - Utility functions used in both processes
- `constants/` - Application constants

### Frontend Internationalization (i18n)

**CRITICAL: Always use i18n translation keys for all user-facing text in the frontend.**

The frontend uses `react-i18next` for internationalization. All labels, buttons, messages, and user-facing text MUST use translation keys.

**Translation file locations:**
- `apps/frontend/src/shared/i18n/locales/en/*.json` - English translations
- `apps/frontend/src/shared/i18n/locales/fr/*.json` - French translations

**Translation namespaces:**
- `common.json` - Shared labels, buttons, common terms
- `navigation.json` - Sidebar navigation items, sections
- `settings.json` - Settings page content
- `dialogs.json` - Dialog boxes and modals
- `tasks.json` - Task/spec related content
- `onboarding.json` - Onboarding wizard content
- `welcome.json` - Welcome screen content

**Usage pattern:**
```tsx
import { useTranslation } from 'react-i18next';

// In component
const { t } = useTranslation(['navigation', 'common']);

// Use translation keys, NOT hardcoded strings
<span>{t('navigation:items.githubPRs')}</span>  // ✅ CORRECT
<span>GitHub PRs</span>                          // ❌ WRONG
```

**When adding new UI text:**
1. Add the translation key to ALL language files (at minimum: `en/*.json` and `fr/*.json`)
2. Use `namespace:section.key` format (e.g., `navigation:items.githubPRs`)
3. Never use hardcoded strings in JSX/TSX files

### End-to-End Testing (Electron App)

**IMPORTANT: When bug fixing or implementing new features in the frontend, AI agents can perform automated E2E testing using the Electron MCP server.**

The Electron MCP server allows QA agents to interact with the running Electron app via Chrome DevTools Protocol:

**Setup:**
1. Start the Electron app with remote debugging enabled:
   ```bash
   npm run dev  # Already configured with --remote-debugging-port=9222
   ```

2. Enable Electron MCP in `apps/backend/.env`:
   ```bash
   ELECTRON_MCP_ENABLED=true
   ELECTRON_DEBUG_PORT=9222  # Default port
   ```

**Available Testing Capabilities:**

QA agents (`qa_reviewer` and `qa_fixer`) automatically get access to Electron MCP tools:

1. **Window Management**
   - `mcp__electron__get_electron_window_info` - Get info about running windows
   - `mcp__electron__take_screenshot` - Capture screenshots for visual verification

2. **UI Interaction**
   - `mcp__electron__send_command_to_electron` with commands:
     - `click_by_text` - Click buttons/links by visible text
     - `click_by_selector` - Click elements by CSS selector
     - `fill_input` - Fill form fields by placeholder or selector
     - `select_option` - Select dropdown options
     - `send_keyboard_shortcut` - Send keyboard shortcuts (Enter, Ctrl+N, etc.)
     - `navigate_to_hash` - Navigate to hash routes (#settings, #create, etc.)

3. **Page Inspection**
   - `get_page_structure` - Get organized overview of page elements
   - `debug_elements` - Get debugging info about buttons and forms
   - `verify_form_state` - Check form state and validation
   - `eval` - Execute custom JavaScript code

4. **Logging**
   - `mcp__electron__read_electron_logs` - Read console logs for debugging

**Example E2E Test Flow:**

```python
# 1. Agent takes screenshot to see current state
agent: "Take a screenshot to see the current UI"
# Uses: mcp__electron__take_screenshot

# 2. Agent inspects page structure
agent: "Get page structure to find available buttons"
# Uses: mcp__electron__send_command_to_electron (command: "get_page_structure")

# 3. Agent clicks a button to navigate
agent: "Click the 'Create New Spec' button"
# Uses: mcp__electron__send_command_to_electron (command: "click_by_text", args: {text: "Create New Spec"})

# 4. Agent fills out a form
agent: "Fill the task description field"
# Uses: mcp__electron__send_command_to_electron (command: "fill_input", args: {placeholder: "Describe your task", value: "Add login feature"})

# 5. Agent submits and verifies
agent: "Click Submit and verify success"
# Uses: click_by_text → take_screenshot → verify result
```

**When to Use E2E Testing:**

- **Bug Fixes**: Reproduce the bug, apply fix, verify it's resolved
- **New Features**: Implement feature, test the UI flow end-to-end
- **UI Changes**: Verify visual changes and interactions work correctly
- **Form Validation**: Test form submission, validation, error handling

**Configuration in `core/client.py`:**

The client automatically enables Electron MCP tools for QA agents when:
- Project is detected as Electron (`is_electron` capability)
- `ELECTRON_MCP_ENABLED=true` is set
- Agent type is `qa_reviewer` or `qa_fixer`

**Note:** Screenshots are automatically compressed (1280x720, quality 60, JPEG) to stay under Claude SDK's 1MB JSON message buffer limit.

## Running the Application

**As a standalone CLI tool**:
```bash
cd apps/backend
python run.py --spec 001
```

**With the Electron frontend**:
```bash
npm start        # Build and run desktop app
npm run dev      # Run in development mode (includes --remote-debugging-port=9222 for E2E testing)
npm run dev:mcp  # Dev mode with Electron MCP debugging
```

**For E2E Testing with QA Agents:**
1. Start the Electron app: `npm run dev`
2. Enable Electron MCP in `apps/backend/.env`: `ELECTRON_MCP_ENABLED=true`
3. Run QA: `python run.py --spec 001 --qa`
4. QA agents will automatically interact with the running app for testing

**Project data storage:**
- `.auto-claude/specs/` - Per-project data (specs, plans, QA reports, memory) - gitignored

## Test Suite Overview

The test suite lives in `tests/` (60+ Python test modules). Key test areas:

**Core Functionality:**
- `test_security.py`, `test_security_cache.py`, `test_security_scanner.py` - Security validation
- `test_worktree.py`, `test_workspace.py` - Git worktree isolation
- `test_discovery.py` - Stack detection accuracy
- `test_agent_architecture.py`, `test_agent_configs.py` - Agent system design
- `test_implementation_plan.py` - Plan data model
- `test_recovery.py` - Agent recovery mechanisms

**Feature Tests:**
- `test_qa_loop.py`, `test_qa_loop_enhancements.py`, `test_qa_criteria.py` - QA system
- `test_qa_report_*.py` (5 modules) - QA reporting
- `test_merge_*.py` (10 modules) - Merge conflict resolution
- `test_review_*.py` (6 modules) - Change review system
- `test_spec_*.py` (3 modules) - Spec pipeline

**Integration Tests:**
- `test_github_pr_e2e.py`, `test_github_pr_review.py` - GitHub automation
- `test_github_bot_detection.py` - GitHub bot handling
- `test_graphiti.py` - Knowledge graph memory
- `test_ci_discovery.py` - CI/CD detection

**Analysis & Runners:**
- `test_project_analyzer.py`, `test_analyzer_port_detection.py` - Project analysis
- `test_roadmap_validation.py` - Roadmap generation
- `test_risk_classifier.py` - Risk assessment
- `test_scan_secrets.py` - Secret scanning

**Run tests:**
```bash
apps/backend/.venv/bin/pytest tests/ -v
apps/backend/.venv/bin/pytest tests/ -m "not slow"  # Skip slow tests
```

## CI/CD Workflows (`.github/workflows/`)

16 active GitHub Actions workflows:

| Workflow | Purpose |
|---|---|
| `ci.yml` | Main CI: lint, test on every commit |
| `lint.yml` | Dedicated linting checks |
| `quality-security.yml` | Code quality and security scanning |
| `release.yml` | Full release pipeline (tag, build all platforms, publish) |
| `beta-release.yml` | Beta release process |
| `prepare-release.yml` | Release preparation automation |
| `build-prebuilds.yml` | Build native Node.js dependencies |
| `validate-version.yml` | Version consistency checks across files |
| `test-on-tag.yml` | Run tests on tagged commits |
| `pr-auto-label.yml` | Auto-label PRs by changed files |
| `issue-auto-label.yml` | Auto-label issues by content |
| `pr-status-gate.yml` | PR readiness enforcement |
| `pr-status-check.yml` | PR status verification |
| `discord-release.yml` | Announce releases to Discord |
| `stale.yml` | Close stale issues and PRs |
| `welcome.yml` | Welcome message for new contributors |

**Release builds target:**
- Windows (NSIS installer)
- macOS Intel (DMG)
- macOS Apple Silicon (DMG)
- Linux (AppImage, .deb, Flatpak)

## Environment Configuration

Key environment variables for `apps/backend/.env`:

| Variable | Purpose | Required |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude Agent SDK authentication | Yes |
| `GRAPHITI_ENABLED` | Enable Graphiti knowledge graph memory | Recommended |
| `ANTHROPIC_API_KEY` | Anthropic API for Graphiti LLM provider | If using Graphiti |
| `LINEAR_API_KEY` | Linear project management integration | Optional |
| `LINEAR_TEAM_ID` | Linear team for task creation | If using Linear |
| `ELECTRON_MCP_ENABLED` | Enable Electron automation for QA | Optional |
| `ELECTRON_DEBUG_PORT` | Electron debugging port (default: 9222) | If using Electron MCP |
| `PUPPETEER_MCP_ENABLED` | Enable Puppeteer web automation | Optional |
| `USE_CLAUDE_MD` | Include CLAUDE.md in agent prompts | Optional |
| `OPENAI_API_KEY` | OpenAI for Graphiti embeddings | If using OpenAI |

## Project Capabilities Detection

The `project_analyzer.py` (facade for `project/` package) automatically detects:

**Languages:** Python, JavaScript/TypeScript, Go, Rust, Java, C++, Ruby, PHP, etc.
**Frameworks:** React, Vue, Angular, Django, FastAPI, Flask, Spring, Express, etc.
**Databases:** PostgreSQL, MySQL, MongoDB, SQLite, Redis, Elasticsearch, etc.
**Infrastructure:** Docker, Kubernetes, AWS, GCP, Azure, Terraform, etc.
**Package Managers:** npm, pip, cargo, maven, gradle, composer, bundler, etc.
**CI/CD:** GitHub Actions, GitLab CI, Jenkins, CircleCI, Travis, etc.

Output: Dynamic security profile (command allowlist) cached in `.auto-claude-security.json`.
