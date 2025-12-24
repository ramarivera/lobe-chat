# Agent Skills Integration Research

> Research document for native [Agent Skills](https://agentskills.io) support in LobeChat.
> Branch: `ramarivera/feat/agentskills-rar`

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [What Are Agent Skills?](#what-are-agent-skills)
- [Current State in LobeChat](#current-state-in-lobechat)
- [Architecture Analysis](#architecture-analysis)
- [Integration Points](#integration-points)
- [Implementation Proposal](#implementation-proposal)
- [MCP Workarounds](#mcp-workarounds)
- [References](#references)

---

## Executive Summary

**Agent Skills** is an open standard (released Dec 18, 2025) for packaging reusable AI workflows as `SKILL.md` files. It has been adopted by major AI tools including Claude.ai, Cursor, VS Code Copilot, GitHub Copilot, OpenAI Codex, and OpenCode.

**LobeChat does NOT currently have native Agent Skills support.** However, the existing architecture provides clear integration points through the **context-engine pipeline** and the **plugin/tool system**.

### Key Findings

| Aspect | Status |
|--------|--------|
| Native Skills Support | Not implemented |
| GitHub Issues/Discussions | None found |
| MCP Workaround Available | Yes (via third-party MCP servers) |
| Best Integration Point | Context Engine Pipeline |
| Recommended Approach | New `SkillsInjector` provider |

---

## What Are Agent Skills?

Agent Skills is an open standard maintained by Anthropic that packages reusable AI procedural knowledge into discoverable, composable units.

### SKILL.md Format

```yaml
---
name: skill-name          # Required: max 64 chars, lowercase + hyphens
description: What it does # Required: max 1024 chars
license: MIT              # Optional
compatibility: Claude Code # Optional
metadata:                 # Optional: arbitrary key-value
  author: example-org
  version: "1.0"
allowed-tools: Bash(git:*) Read Write  # Optional, experimental
---

# Skill Instructions (Markdown body)

Step-by-step instructions, examples, edge cases...
```

### Directory Structure

```
skill-name/
├── SKILL.md           # Required - Instructions and metadata
├── scripts/           # Optional - Executable code
├── references/        # Optional - Docs loaded on-demand
└── assets/            # Optional - Templates, images
```

### Progressive Disclosure (Key Feature)

1. **Metadata** (~100 tokens): name + description always in context
2. **Instructions** (<5000 tokens): SKILL.md body loaded when skill activates
3. **Resources** (as needed): scripts/references/assets loaded only when required

### Current Adopters

| Product | Native Support |
|---------|----------------|
| Claude.ai | Yes |
| Claude Code | Yes |
| Cursor | Yes |
| VS Code (Copilot) | Yes |
| GitHub Copilot | Yes |
| OpenAI Codex | Yes |
| OpenCode | Yes |
| Amp | Yes |
| Letta | Yes |
| goose | Yes |
| **LobeChat** | **No** (MCP workaround only) |

---

## Current State in LobeChat

### No Native Support

LobeChat does not have built-in SKILL.md parsing or skill discovery. There are no existing GitHub issues or discussions requesting this feature.

### Existing Workarounds via MCP

Two MCP servers can provide Skills functionality:

1. **MCP Agent Skills Server** - https://github.com/aasm3535/skills-mcp-server
2. **Tiger Skills MCP Server** - https://github.com/timescale/tiger-skills-mcp-server

See [MCP Workarounds](#mcp-workarounds) section for configuration details.

---

## Architecture Analysis

### How LobeChat Assembles Context

The **Context Engine Pipeline** (`@lobechat/context-engine`) is responsible for assembling the final prompt sent to LLMs. It uses a series of processors and providers:

```
src/services/chat/contextEngineering.ts:69-131

Pipeline Order:
1. HistoryTruncateProcessor    - Limits conversation history
2. SystemRoleInjector          - Injects agent's systemRole
3. KnowledgeInjector           - Injects file contents + KB metadata
4. ToolSystemRoleProvider      - Injects plugin system prompts
5. HistorySummaryProvider      - Injects conversation summary
6. InputTemplateProcessor      - Applies input templates
7. PlaceholderVariablesProcessor - Replaces {{date}}, {{time}}, etc.
8. GroupMessageFlattenProcessor
9. MessageContentProcessor
10. ToolCallProcessor
11. ToolMessageReorder
12. MessageCleanupProcessor
```

### Key Files: Context Engine

| File | Purpose |
|------|---------|
| `packages/context-engine/src/providers/SystemRoleInjector.ts` | Injects `systemRole` as first system message |
| `packages/context-engine/src/providers/KnowledgeInjector.ts` | Injects file contents and KB metadata |
| `packages/context-engine/src/providers/ToolSystemRole.ts` | Injects plugin system prompts |
| `packages/context-engine/src/providers/HistorySummary.ts` | Injects conversation summary |
| `src/services/chat/contextEngineering.ts` | **Main pipeline orchestrator** |

### How Agents Are Configured

Agents are stored in the `agents` database table with the following key fields:

```typescript
// packages/database/src/schemas/agent.ts
{
  systemRole: text,            // THE SYSTEM PROMPT
  model: text,                 // LLM model name
  provider: text,              // Model provider
  plugins: jsonb<string[]>,    // Enabled plugin IDs
  // ... other fields
}
```

### Key Files: Agent System

| File | Purpose |
|------|---------|
| `packages/database/src/schemas/agent.ts` | Drizzle ORM schema for `agents` table |
| `packages/types/src/agent/item.ts` | `LobeAgentConfig` TypeScript interface |
| `packages/const/src/settings/agent.ts` | Default agent configuration |
| `src/store/agent/store.ts` | Zustand store for agent state |
| `src/store/agent/slices/chat/selectors/agent.ts` | Agent selectors |

### How Plugins/Tools Work

LobeChat supports multiple tool types through a unified plugin system:

- **Builtin Tools** - Native tools like web-browsing, code-interpreter
- **Marketplace Plugins** - Community plugins from LobeHub
- **MCP Servers** - Model Context Protocol integrations
- **Custom Plugins** - User-defined plugins

### Key Files: Plugin System

| File | Purpose |
|------|---------|
| `src/tools/index.ts` | Exports `builtinTools` array |
| `src/store/tool/store.ts` | Main tool store with all slices |
| `src/store/tool/slices/mcpStore/action.ts` | MCP installation & management |
| `src/services/mcp.ts` | MCP tool invocation service |
| `src/store/chat/slices/plugin/actions/pluginTypes.ts` | Tool invocation dispatch |

---

## Integration Points

### Option 1: New Context Engine Provider (Recommended)

Create a **`SkillsInjector`** provider in the context-engine pipeline:

```
Proposed Pipeline:
1. HistoryTruncateProcessor
2. SystemRoleInjector
3. **SkillsInjector**        ← NEW: Inject skill metadata + active instructions
4. KnowledgeInjector
5. ToolSystemRoleProvider
...
```

**Why This Approach:**
- Aligns with existing architecture patterns
- Progressive disclosure at the pipeline level (not via tool calls)
- Skill metadata always in context (like current adopters)
- Clean separation of concerns

**Files to Create:**
- `packages/context-engine/src/providers/SkillsInjector.ts`

**Files to Modify:**
- `src/services/chat/contextEngineering.ts:69-131`

### Option 2: Extend Knowledge System

Treat SKILL.md files as a special knowledge type. Skills are conceptually similar to "knowledge" — files with content that inform the agent.

**Files to Modify:**
- `packages/database/src/schemas/agent.ts` — Add `skills` column
- `src/store/agent/slices/chat/selectors/agent.ts` — Add `currentAgentSkills` selector
- `packages/context-engine/src/providers/KnowledgeInjector.ts` — Extend to handle skills

### Option 3: New Builtin Tool

Add Skills as a builtin tool (similar to `lobe-knowledge-base`):

```typescript
// Proposed: src/tools/skills/index.ts
export const SkillsManifest: BuiltinToolManifest = {
  identifier: 'lobe-skills',
  api: [
    { name: 'listSkills', description: 'List available skills with metadata' },
    { name: 'acquireSkill', description: 'Load a skill\'s full instructions' },
    { name: 'executeSkillScript', description: 'Run a skill script' },
  ],
  systemRole: skillsSystemPrompt,
};
```

**Files to Create:**
- `src/tools/skills/` directory structure

**Files to Modify:**
- `src/tools/index.ts:11-40` — Add to `builtinTools` array

---

## Implementation Proposal

### Phase 1: Parser & Types

Create SKILL.md parser and TypeScript interfaces:

```typescript
// Proposed: packages/types/src/skill/index.ts
export interface SkillMetadata {
  name: string;           // Required
  description: string;    // Required
  license?: string;
  compatibility?: string;
  metadata?: Record<string, unknown>;
  allowedTools?: string[];
}

export interface Skill {
  metadata: SkillMetadata;
  instructions: string;   // SKILL.md markdown body
  path: string;           // Filesystem path
  scripts?: string[];     // Available scripts
  references?: string[];  // Available reference docs
}
```

**Files to Create:**
- `packages/types/src/skill/index.ts`
- `src/libs/skills/parser.ts` — YAML frontmatter + Markdown parser

### Phase 2: Context Engine Provider

Implement progressive disclosure in the pipeline:

```typescript
// Proposed: packages/context-engine/src/providers/SkillsInjector.ts
export class SkillsInjector extends BaseProvider {
  readonly name = 'SkillsInjector';

  protected async doProcess(context: PipelineContext): Promise<PipelineContext> {
    // 1. Always inject skill metadata list (names + descriptions)
    //    ~100 tokens per skill
    
    // 2. For active/relevant skills, inject full SKILL.md instructions
    //    Based on conversation context or explicit activation
    
    // 3. Make scripts available via tool system
  }
}
```

**Files to Create:**
- `packages/context-engine/src/providers/SkillsInjector.ts`

**Files to Modify:**
- `src/services/chat/contextEngineering.ts`

### Phase 3: Storage & Discovery

**For Desktop App (Filesystem-based):**

```typescript
// Skill directories to scan
const SKILL_DIRECTORIES = [
  '~/.lobechat/skills/',           // User skills
  './skills/',                      // Project/workspace skills
  '~/.config/lobechat/skills/',    // XDG config location
];
```

**For Web App (Database-based):**

```typescript
// Proposed: packages/database/src/schemas/skill.ts
export const skills = pgTable('skills', {
  id: text('id').primaryKey(),
  name: varchar('name', { length: 64 }).notNull(),
  description: varchar('description', { length: 1024 }),
  instructions: text('instructions'),
  metadata: jsonb('metadata'),
  userId: text('user_id').notNull(),
  // ...
});
```

**Files to Create:**
- `src/services/skills.ts` — Skill loading service
- `src/store/skills/` — Zustand store for skills state
- `packages/database/src/schemas/skill.ts` (optional, for persistence)

### Phase 4: UI Integration

| Feature | Location |
|---------|----------|
| Skills settings panel | `src/app/settings/` |
| Skill indicator in chat | `src/features/Conversation/` |
| Skill marketplace | `src/features/PluginStore/` (extend existing) |

### Phase 5: Script Execution

Integrate with existing MCP/tool execution infrastructure:

- `src/server/services/mcp/` — Existing MCP service handles script execution
- `src/tools/executionRuntimes.ts` — Runtime registry for builtin tools

---

## MCP Workarounds

Until native support is implemented, these MCP servers provide Skills functionality:

### Option 1: MCP Agent Skills Server

- **GitHub:** https://github.com/aasm3535/skills-mcp-server
- **npm:** `npx mcp-agent-skills`

**LobeChat Configuration:**
```json
{
  "mcpServers": {
    "agent-skills": {
      "command": "npx",
      "args": ["-y", "mcp-agent-skills"]
    }
  }
}
```

### Option 2: Tiger Skills MCP Server (by Timescale)

- **GitHub:** https://github.com/timescale/tiger-skills-mcp-server
- **License:** Apache 2.0

Supports both local directories AND GitHub repos:

```yaml
# skills.yaml
local-collection:
  type: local_collection
  path: ./skills

anthropic-skills:
  type: github_collection
  repo: anthropics/skills
  path: ./skills
```

**LobeChat Configuration:**
```json
{
  "mcpServers": {
    "tiger-skills": {
      "command": "node",
      "args": ["dist/index.js"],
      "env": {
        "GITHUB_TOKEN": "ghp_xxx"
      }
    }
  }
}
```

### Trade-offs: Native vs MCP Workaround

| Aspect | Native Implementation | MCP Workaround |
|--------|----------------------|----------------|
| Auto-discovery | Scans folders automatically | Requires MCP server config |
| Progressive disclosure | Built into pipeline | Via tool calls (adds latency) |
| Context efficiency | Optimal (metadata always present) | Less efficient (tool call overhead) |
| Script execution | Integrated with tool system | Via MCP server |
| Setup complexity | Zero config for project skills | MCP server setup required |
| GitHub skill repos | Direct filesystem access | Tiger Skills supports this |

---

## References

### Agent Skills Standard

| Resource | URL |
|----------|-----|
| Specification | https://agentskills.io/specification |
| GitHub Repository | https://github.com/agentskills/agentskills |
| Anthropic Example Skills | https://github.com/anthropics/skills |
| Awesome Agent Skills | https://github.com/skillmatic-ai/awesome-agent-skills |

### Analysis & Blog Posts

| Resource | URL |
|----------|-----|
| Simon Willison's Analysis | https://simonwillison.net/2025/Dec/19/agent-skills/ |
| Anthropic Blog Post | https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills |

### MCP Server Implementations

| Resource | URL |
|----------|-----|
| MCP Agent Skills Server | https://github.com/aasm3535/skills-mcp-server |
| Tiger Skills MCP Server | https://github.com/timescale/tiger-skills-mcp-server |
| LobeHub MCP Directory | https://lobehub.com/mcp |

### LobeChat Codebase (Key Files)

| Purpose | File Path |
|---------|-----------|
| Context Engineering Pipeline | `src/services/chat/contextEngineering.ts` |
| System Role Injection | `packages/context-engine/src/providers/SystemRoleInjector.ts` |
| Knowledge Injection | `packages/context-engine/src/providers/KnowledgeInjector.ts` |
| Tool System Roles | `packages/context-engine/src/providers/ToolSystemRole.ts` |
| Agent Database Schema | `packages/database/src/schemas/agent.ts` |
| Agent Types | `packages/types/src/agent/item.ts` |
| Default Agent Config | `packages/const/src/settings/agent.ts` |
| Agent Store | `src/store/agent/store.ts` |
| Builtin Tools Registry | `src/tools/index.ts` |
| Tool Store | `src/store/tool/store.ts` |
| MCP Service | `src/services/mcp.ts` |
| MCP Store Actions | `src/store/tool/slices/mcpStore/action.ts` |

---

## Feature Request Template

Ready-to-use template for opening a GitHub issue:

```markdown
## Feature Request: Native Agent Skills Support

### Summary
Add native support for the Agent Skills open standard (agentskills.io) to LobeChat.

### Background
Agent Skills is an open standard (released Dec 2025) for packaging reusable AI workflows 
as SKILL.md files. It's been adopted by: Claude.ai, Cursor, VS Code, GitHub Copilot, 
OpenAI Codex, OpenCode, Amp, Letta, and goose.

### Current State
LobeChat has excellent MCP support, and Skills can be used via MCP servers 
(mcp-agent-skills, tiger-skills-mcp-server). However, native integration would provide:
- Auto-discovery of skills from ~/.lobechat/skills or project folders
- Seamless progressive disclosure (metadata → full SKILL.md → resources)
- Better UX than MCP tool invocation
- Parity with other major AI tools

### Proposed Implementation
1. Add `SkillsInjector` to context-engine pipeline
2. Scan configurable skill directories on startup
3. Load name/description into agent context
4. Expose "acquire_skill" mechanism when agent determines relevance
5. Support script execution from skills

### References
- Spec: https://agentskills.io/specification
- Example skills: https://github.com/anthropics/skills
- MCP workaround: https://lobehub.com/mcp/aasm3535-skills-mcp-server
- Research: See AGENTSKILLS.md in repository
```

---

## Next Steps

1. **Open GitHub Feature Request** at https://github.com/lobehub/lobe-chat/issues/new
2. **Implement SkillsInjector** as proof-of-concept
3. **Add SKILL.md parser** using existing YAML libraries
4. **Integrate with Desktop app** for filesystem-based skill discovery
5. **Validate skills** with: `pip install skills-ref && skills-ref validate ./my-skill`

---

*Document created: December 2025*
*Branch: `ramarivera/feat/agentskills-rar`*
