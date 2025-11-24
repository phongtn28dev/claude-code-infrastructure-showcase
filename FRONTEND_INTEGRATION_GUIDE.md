# Front-End Integration Guide

Complete guide for integrating Claude Code infrastructure into front-end projects.

---

## Scenario 1: React + MUI v7 Project (Perfect Match)

### Prerequisites
- React 18+
- MUI v7
- TypeScript
- TanStack Query (React Query)
- TanStack Router (or React Router)

### Integration Time: 20 minutes

---

### Step 1: Copy Essential Hooks (5 minutes)

```bash
# Navigate to your project root
cd /path/to/your-frontend-project

# Create hooks directory if it doesn't exist
mkdir -p .claude/hooks

# Copy skill activation hook (both files)
cp /path/to/showcase/.claude/hooks/skill-activation-prompt.sh .claude/hooks/
cp /path/to/showcase/.claude/hooks/skill-activation-prompt.ts .claude/hooks/

# Copy file tracking hook
cp /path/to/showcase/.claude/hooks/post-tool-use-tracker.sh .claude/hooks/

# Make hooks executable
chmod +x .claude/hooks/*.sh

# Install hook dependencies
cd .claude/hooks
npm install
cd ../..
```

**What these hooks do:**
- `skill-activation-prompt` - Auto-suggests skills based on your prompts and files
- `post-tool-use-tracker` - Tracks which files you're working on

---

### Step 2: Copy Frontend Skill (5 minutes)

```bash
# Create skills directory
mkdir -p .claude/skills

# Copy the frontend skill with all resources
cp -r /path/to/showcase/.claude/skills/frontend-dev-guidelines .claude/skills/

# Verify it copied correctly
ls -la .claude/skills/frontend-dev-guidelines/
# You should see:
# - SKILL.md (main skill file)
# - resources/ (directory with 11 resource files)
```

**What this skill provides:**
- React best practices (Suspense, lazy loading, hooks)
- MUI v7 patterns (Grid2 with size prop, modern styling)
- TanStack Query patterns (useSuspenseQuery)
- File organization (features/ pattern)
- Performance optimization
- TypeScript standards

---

### Step 3: Create skill-rules.json (5 minutes)

Create `.claude/skills/skill-rules.json` with your project's structure:

**For single React app (src/ directory):**
```json
{
  "frontend-dev-guidelines": {
    "type": "guardrail",
    "enforcement": "block",
    "priority": "high",
    "description": "React/TypeScript/MUI v7 development guidelines",
    "promptTriggers": {
      "keywords": [
        "react",
        "component",
        "mui",
        "material-ui",
        "styling",
        "grid",
        "query",
        "fetch",
        "router",
        "routing",
        "suspense",
        "loading",
        "frontend",
        "ui",
        "interface"
      ],
      "intentPatterns": [
        "create.*component",
        "add.*component",
        "build.*ui",
        "style.*component",
        "fetch.*data",
        "routing",
        "navigation"
      ]
    },
    "fileTriggers": {
      "pathPatterns": [
        "src/**/*.tsx",
        "src/**/*.ts",
        "src/components/**/*",
        "src/features/**/*",
        "src/pages/**/*"
      ],
      "contentPatterns": [
        "import.*@mui",
        "import.*react",
        "import.*@tanstack",
        "Grid.*size=",
        "useSuspenseQuery",
        "createFileRoute"
      ]
    }
  },
  "skill-developer": {
    "type": "domain",
    "enforcement": "suggest",
    "priority": "medium",
    "description": "Creating and managing Claude Code skills",
    "promptTriggers": {
      "keywords": [
        "skill",
        "create skill",
        "skill-rules",
        "hook",
        "trigger"
      ]
    }
  }
}
```

**For monorepo (apps/web/src or packages/frontend/src):**
```json
{
  "frontend-dev-guidelines": {
    "type": "guardrail",
    "enforcement": "block",
    "priority": "high",
    "description": "React/TypeScript/MUI v7 development guidelines",
    "promptTriggers": {
      "keywords": [
        "react",
        "component",
        "mui",
        "material-ui",
        "styling",
        "grid",
        "query",
        "fetch",
        "router",
        "routing",
        "suspense",
        "loading",
        "frontend",
        "ui",
        "interface"
      ]
    },
    "fileTriggers": {
      "pathPatterns": [
        "apps/web/src/**/*.tsx",
        "apps/web/src/**/*.ts",
        "packages/ui/src/**/*.tsx",
        "apps/frontend/**/*.tsx"
      ],
      "contentPatterns": [
        "import.*@mui",
        "import.*react",
        "Grid.*size="
      ]
    }
  }
}
```

**IMPORTANT:** Replace the `pathPatterns` with YOUR actual directory structure!

---

### Step 4: Update settings.json (5 minutes)

Update your `.claude/settings.json` to include the hooks:

**If you DON'T have settings.json yet:**
```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/skill-activation-prompt.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/post-tool-use-tracker.sh"
          }
        ]
      }
    ]
  }
}
```

**If you ALREADY have settings.json:**

Add the hooks sections to your existing config. Merge carefully:

```json
{
  // ... your existing settings ...
  "hooks": {
    // ... your existing hooks (if any) ...
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/skill-activation-prompt.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/post-tool-use-tracker.sh"
          }
        ]
      }
    ]
  }
}
```

---

### Step 5: Add Useful Agents (Optional - 2 minutes)

These agents work great for front-end development:

```bash
# Create agents directory
mkdir -p .claude/agents

# Copy useful agents
cp /path/to/showcase/.claude/agents/frontend-error-fixer.md .claude/agents/
cp /path/to/showcase/.claude/agents/code-architecture-reviewer.md .claude/agents/
cp /path/to/showcase/.claude/agents/refactor-planner.md .claude/agents/
cp /path/to/showcase/.claude/agents/documentation-architect.md .claude/agents/
```

**What each agent does:**
- `frontend-error-fixer` - Debugs React errors, TypeScript errors, build failures
- `code-architecture-reviewer` - Reviews component structure and patterns
- `refactor-planner` - Plans component refactoring and reorganization
- `documentation-architect` - Creates component documentation

---

### Step 6: Verify Integration (3 minutes)

```bash
# 1. Check hooks are executable
ls -la .claude/hooks/*.sh
# Should show: -rwxr-xr-x (executable)

# 2. Validate skill-rules.json syntax
cat .claude/skills/skill-rules.json | jq .
# Should parse without errors

# 3. Check hook dependencies installed
ls .claude/hooks/node_modules/
# Should show packages if package.json exists

# 4. Validate settings.json
cat .claude/settings.json | jq .
# Should parse without errors

# 5. Check skill exists
ls .claude/skills/frontend-dev-guidelines/
# Should show SKILL.md and resources/
```

---

### Step 7: Test the Integration! (2 minutes)

**Test 1: File-based activation**
```bash
# 1. Open a React component file
# 2. Start editing it
# 3. Ask Claude: "How should I structure this component?"
# ✅ Expected: frontend-dev-guidelines skill should be auto-suggested
```

**Test 2: Keyword activation**
```bash
# Ask Claude: "Help me create a new MUI component with a Grid"
# ✅ Expected: Skill activates and provides MUI v7 guidance (Grid2 with size prop)
```

**Test 3: Guardrail enforcement**
```bash
# Ask Claude: "Create a component with <Grid container spacing={2}>"
# ✅ Expected: Skill BLOCKS and suggests MUI v7 pattern: <Grid2 container spacing={2}>
```

**Test 4: Agent usage**
```bash
# Ask: "Use the frontend-error-fixer agent to debug this error"
# ✅ Expected: Agent launches and investigates the error
```

---

### Your Project Structure Should Look Like:

```
your-frontend-project/
├── .claude/
│   ├── hooks/
│   │   ├── skill-activation-prompt.sh      ✅
│   │   ├── skill-activation-prompt.ts      ✅
│   │   ├── post-tool-use-tracker.sh        ✅
│   │   ├── package.json                    ✅
│   │   └── node_modules/                   ✅
│   ├── skills/
│   │   ├── frontend-dev-guidelines/        ✅
│   │   │   ├── SKILL.md
│   │   │   └── resources/
│   │   │       ├── component-patterns.md
│   │   │       ├── styling-guide.md
│   │   │       ├── data-fetching.md
│   │   │       ├── routing-guide.md
│   │   │       └── ... (11 total)
│   │   └── skill-rules.json                ✅
│   ├── agents/
│   │   ├── frontend-error-fixer.md         ✅
│   │   ├── code-architecture-reviewer.md   ✅
│   │   └── refactor-planner.md             ✅
│   └── settings.json                       ✅
├── src/
│   ├── components/
│   ├── features/
│   └── pages/
└── package.json
```

---

## Scenario 2: React + Different UI Library (Requires Adaptation)

**Examples:** React + Ant Design, React + Chakra UI, React + Tailwind

### What to Do:

**Option A: Adapt the Frontend Skill**

The frontend-dev-guidelines skill has MUI v7 specific examples. You can:

1. Copy the skill
2. Replace MUI examples with your UI library
3. Keep the framework-agnostic patterns

**What transfers (keep these):**
- ✅ File organization (features/ pattern)
- ✅ React patterns (Suspense, lazy loading, hooks)
- ✅ Data fetching (useSuspenseQuery)
- ✅ Performance optimization
- ✅ TypeScript standards
- ✅ Loading/error state patterns

**What to replace:**
- ❌ MUI Grid2 → Your grid component
- ❌ MUI styling patterns → Your styling approach
- ❌ MUI component imports → Your component imports

**Adaptation time:** 30-45 minutes

---

**Option B: Create Minimal Frontend Skill**

Extract only framework-agnostic patterns:

```bash
# 1. Copy the skill
cp -r /path/to/showcase/.claude/skills/frontend-dev-guidelines .claude/skills/react-dev-guidelines

# 2. Edit SKILL.md
# Remove MUI-specific sections
# Keep: React patterns, file organization, performance

# 3. Update skill-rules.json
{
  "react-dev-guidelines": {
    "fileTriggers": {
      "pathPatterns": [
        "src/**/*.tsx"
      ]
    },
    "promptTriggers": {
      "keywords": ["react", "component", "fetch", "routing"]
    }
  }
}
```

---

## Scenario 3: Vue / Angular / Svelte (Heavy Adaptation Required)

### Recommended Approach:

**Use the showcase as a template, create your own skill:**

```bash
# 1. Install hooks (they work for ANY framework)
cp /path/to/showcase/.claude/hooks/skill-activation-prompt.* .claude/hooks/
cp /path/to/showcase/.claude/hooks/post-tool-use-tracker.sh .claude/hooks/
chmod +x .claude/hooks/*.sh

# 2. Copy skill-developer skill (teaches you to create skills)
cp -r /path/to/showcase/.claude/skills/skill-developer .claude/skills/

# 3. Copy agents (framework-agnostic)
cp /path/to/showcase/.claude/agents/code-architecture-reviewer.md .claude/agents/
cp /path/to/showcase/.claude/agents/refactor-planner.md .claude/agents/

# 4. Create your own frontend skill using skill-developer guidance
mkdir -p .claude/skills/vue-dev-guidelines  # or angular-dev-guidelines
```

**Create a custom skill structure:**

`.claude/skills/vue-dev-guidelines/SKILL.md`:
```markdown
---
name: vue-dev-guidelines
description: Vue 3 development patterns and best practices
---

# Vue Development Guidelines

## Purpose
Provide Vue 3 Composition API patterns, component organization, and best practices.

## When to Use This Skill
- Creating Vue components
- Using Composition API
- Styling with [your UI library]
- State management with Pinia
- Routing with Vue Router

## Quick Reference

### Component Pattern
\`\`\`vue
<script setup lang="ts">
import { ref, computed } from 'vue'

interface Props {
  title: string
}

const props = defineProps<Props>()
const count = ref(0)
</script>

<template>
  <div>
    <h1>{{ props.title }}</h1>
    <button @click="count++">Count: {{ count }}</button>
  </div>
</template>
\`\`\`

### File Organization
\`\`\`
src/
├── features/
│   └── user-management/
│       ├── components/
│       │   ├── UserList.vue
│       │   └── UserCard.vue
│       ├── composables/
│       │   └── useUsers.ts
│       └── types.ts
\`\`\`

## Resource Files
- [Component Patterns](resources/component-patterns.md)
- [Composables Guide](resources/composables.md)
- [Styling](resources/styling.md)
```

**skill-rules.json for Vue:**
```json
{
  "vue-dev-guidelines": {
    "type": "domain",
    "enforcement": "suggest",
    "priority": "high",
    "promptTriggers": {
      "keywords": [
        "vue",
        "component",
        "composable",
        "pinia",
        "vue router",
        "ref",
        "reactive",
        "computed"
      ]
    },
    "fileTriggers": {
      "pathPatterns": [
        "src/**/*.vue",
        "src/components/**/*",
        "src/composables/**/*"
      ],
      "contentPatterns": [
        "defineComponent",
        "defineProps",
        "ref\\(",
        "reactive\\(",
        "computed\\("
      ]
    }
  }
}
```

---

## Common Front-End Integration Patterns

### Pattern 1: Next.js Project

```json
{
  "frontend-dev-guidelines": {
    "fileTriggers": {
      "pathPatterns": [
        "app/**/*.tsx",          // App Router
        "pages/**/*.tsx",        // Pages Router
        "components/**/*.tsx",
        "src/app/**/*.tsx",
        "src/components/**/*.tsx"
      ]
    }
  }
}
```

### Pattern 2: Vite Project

```json
{
  "frontend-dev-guidelines": {
    "fileTriggers": {
      "pathPatterns": [
        "src/**/*.tsx",
        "src/components/**/*",
        "src/features/**/*",
        "src/pages/**/*"
      ]
    }
  }
}
```

### Pattern 3: Monorepo (Multiple Front-End Apps)

```json
{
  "frontend-dev-guidelines": {
    "fileTriggers": {
      "pathPatterns": [
        "apps/web/src/**/*.tsx",
        "apps/admin/src/**/*.tsx",
        "packages/ui/src/**/*.tsx",
        "packages/shared-components/**/*.tsx"
      ]
    }
  }
}
```

---

## Troubleshooting Front-End Integration

### Issue: Skill doesn't activate when editing React files

**Check:**
```bash
# 1. Are you editing .tsx files?
# Skill only triggers on files matching pathPatterns

# 2. Does your path match skill-rules.json?
cat .claude/skills/skill-rules.json | grep -A 5 pathPatterns

# 3. Are hooks running?
ls -la .claude/hooks/*.sh | grep rwx
```

**Fix:**
Update `pathPatterns` to match YOUR directory structure:
```json
{
  "pathPatterns": [
    "src/**/*.tsx",      // ← Make sure this matches where your components are!
    "components/**/*.tsx"
  ]
}
```

---

### Issue: MUI v7 patterns suggested but I use MUI v6

**Fix:**
Edit the frontend-dev-guidelines skill to use MUI v6 patterns, or:

1. Change enforcement from "block" to "suggest" in skill-rules.json
2. Adapt the skill for MUI v6
3. Or skip the frontend skill entirely

---

### Issue: Hooks installed but skills don't auto-suggest

**Check:**
```bash
# 1. Is skill-rules.json valid?
cat .claude/skills/skill-rules.json | jq .

# 2. Are hooks in settings.json?
cat .claude/settings.json | grep -A 10 hooks

# 3. Test hook manually
./.claude/hooks/skill-activation-prompt.sh
```

---

## Quick Start Cheat Sheet

**For React + MUI v7 (20 minutes):**
```bash
# 1. Copy hooks
cp showcase/.claude/hooks/skill-activation-prompt.* .claude/hooks/
cp showcase/.claude/hooks/post-tool-use-tracker.sh .claude/hooks/
chmod +x .claude/hooks/*.sh

# 2. Install dependencies
cd .claude/hooks && npm install && cd ../..

# 3. Copy skill
cp -r showcase/.claude/skills/frontend-dev-guidelines .claude/skills/

# 4. Create skill-rules.json (customize pathPatterns!)
cp showcase/.claude/skills/skill-rules.json .claude/skills/

# 5. Update settings.json with hooks
# (Add UserPromptSubmit and PostToolUse hooks)

# 6. Copy agents
cp showcase/.claude/agents/frontend-error-fixer.md .claude/agents/
cp showcase/.claude/agents/code-architecture-reviewer.md .claude/agents/

# 7. Test!
# Edit a .tsx file and ask Claude for help
```

---

## What You Get After Integration

### Auto-Activation
- ✅ Edit a React component → Skill suggests automatically
- ✅ Ask about "Grid layout" → MUI v7 patterns provided
- ✅ Request "data fetching" → useSuspenseQuery pattern shown
- ✅ Create "routing" → TanStack Router guidance

### Guardrails
- ⚠️ Prevents MUI v6 → v7 breaking changes
- ⚠️ Catches old Grid patterns (container/item props)
- ⚠️ Suggests modern Grid2 with size prop

### Agent Support
- 🤖 Debug React errors automatically
- 🤖 Review component architecture
- 🤖 Plan refactoring strategies
- 🤖 Generate documentation

---

## Next Steps

1. **Choose your scenario above**
2. **Follow the step-by-step commands**
3. **Verify integration with tests**
4. **Start using Claude with auto-activating skills!**

**Need help?** Ask:
- "Why isn't my skill activating?"
- "How do I adapt this for Vue?"
- "Can you review my skill-rules.json?"
