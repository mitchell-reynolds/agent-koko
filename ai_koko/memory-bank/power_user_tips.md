---
title: "Power User Tips"
description: "Best practices for effective AI agent use, adapted from Boris Cherny's tips and real-world experience"
---

# Power User Tips for AI Agents

Curated tips for getting the most out of AI coding agents. These apply across tools (Claude Code, Cursor, Antigravity, Codex, Jules).

## 1. Run Multiple Agents in Parallel

Run 5+ agent sessions in parallel in your terminal or browser. Number your tabs and use system notifications to know when an agent needs input. Hand off sessions between local and cloud (e.g., start locally, continue in browser).

## 2. Use the Best Model Available

Use the most capable model available, even if it's slower. A smarter model requires less steering, is better at tool use, and is almost always faster end-to-end than a smaller model that needs more corrections.

## 3. Maintain a Living AGENT.md

Your team should share a single root instructions file (`AGENT.md` / `CLAUDE.md` / rules). Check it into git, and the whole team contributes multiple times a week. **Anytime the agent does something incorrectly, add it to the file so it knows not to do it next time.** This is the single most impactful thing you can do.

## 4. Compound During Code Review

During code review, tag the AI agent on coworkers' PRs to add learnings to the `AGENT.md` as part of the PR. This is Compounding Engineering — each cycle makes the system smarter.

## 5. Start in Plan Mode

Most sessions should start in plan mode. Go back and forth with the agent until you like its plan. From there, switch into auto-accept/implementation mode and the agent can usually execute it in one shot. **A good plan is really important!**

## 6. Use Slash Commands / Workflows for Inner Loops

Create reusable commands for every "inner loop" workflow you do multiple times a day (commit-push-pr, run-tests, deploy, etc.). This saves you from repeated prompting and makes it so the agent can use these workflows too.

## 7. Use Sub-Agents / Skills for Specialized Workflows

Use specialized sub-agents for common workflows: a code-simplifier agent that cleans up code after work is done, a verifier agent that tests end-to-end, etc. Think of sub-agents as automating the most common workflows you do for most PRs.

## 8. Format Code Automatically

Use a post-tool hook or formatter (Prettier, Black, etc.) to auto-format code after the agent edits. The agent usually generates well-formatted code out of the box — the formatter handles the last 10% to avoid CI formatting errors.

## 9. Pre-Allow Safe Commands

Instead of skipping all permissions, pre-allow common bash commands you know are safe in your environment. This avoids unnecessary permission prompts while maintaining security. Share these allowlists with your team.

## 10. Integrate Your Tools

Let the agent use all your tools: Slack (via MCP), database CLIs (BigQuery, psql), error tracking (Sentry), etc. The more tools the agent has access to, the more autonomous it can be. Share tool configurations with your team.

## 11. Verify Long-Running Tasks

For long-running tasks, verify work automatically:
- Prompt the agent to verify its own work with a background agent when done
- Use a stop hook for deterministic verification
- Use permission modes that allow the agent to cook without being blocked

## 12. Give the Agent a Verification Loop

**Probably the most important tip**: Give the agent a way to verify its work. If the agent has a feedback loop, it will 2-3x the quality of the final result.

Verification looks different for each domain:
- **Backend**: Run a test suite, check API responses
- **Frontend**: Test the UI in a browser or simulator
- **CLI**: Run the command and check output
- **Data**: Validate output against expected results

Make sure to invest in making verification rock-solid — it's the highest-leverage improvement you can make.

## 13. Start Sessions From Anywhere

Start agent sessions from your phone (mobile apps) in the morning and throughout the day, and check in on them later. This maximizes throughput by keeping agents working while you're away from your desk.
