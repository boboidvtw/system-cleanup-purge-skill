# AI Agent Skill: System Cleanup Purge 🧹

A specialized skill protocol designed for AI coding agents (such as Google Antigravity, Claude Code, or other local AI operators) to safely, thoroughly, and completely eradicate a specific project's footprint from a local environment.

## 🎯 Purpose

When working extensively with AI agents, they interact with the filesystem, create code trackers, record interaction screenshots, update permanent "memories" and ledger JSONs. When you want to completely discard a failed or obsolete project, merely deleting the project folder is not enough. The AI might still hallucinate or resurrect the project later due to "residual memory" stored in its contextual databases.

This skill provides a standardized workflow (`SKILL.md`) that teaches the AI how to perform a **Zero-Trace Cleanup**:
1. Purging source directories, configuration folders, logs, and binaries.
2. Wiping brain dialog logs and screenshot histories.
3. Precisely editing (rather than just deleting) crucial long-term memory files (`local_model_memory.md`, ledger JSONs) to surgically remove any mention of the target project while keeping multi-project memory intact.
4. Performing a final `grep` validation to ensure absolutely zero remaining trace.

## 🛠 Usage

1. Copy the `SKILL.md` file into your local AI's skills repository (e.g., `~/.gemini/antigravity/skills/system-cleanup-purge/SKILL.md`).
2. When chatting with your AI agent, prompt: 
   > *"Run the system-cleanup-purge skill on the project named [Project_Keyword]"*
3. The AI will read the skill definition and follow the outlined steps to conduct a safe and comprehensive system purge.

---
*Created by Boboi System*
