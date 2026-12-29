# alderawi_agent

Android AI agent app built in Mohamed's own way, inspired by open-source phone agents but with a distinct identity and stronger prompts.

## Core features
- Live voice call with the agent, hands-free, with interruption support
- Per-agent avatars in one visual style, different shapes chosen from settings
- Chat and menus inspired by Grok's bot: clean, fast, smooth navigation
- Easy provider linking: OpenCode, Antigravity, Claude Code, Codex, Gemini, Grok
- Automatic fallback through free models in order when one hits its limit
- Well-placed terminal that can be minimized or expanded to watch the work
- Themes including AMOLED true black
- Floating bubble over other apps during work, avatar seeing and interacting with the screen
- Approval before sending, posting, buying, or deleting

## Design rules
- No obvious AI-generated design: no purple-blue gradients, no generic icons, no empty marketing copy
- Fast, smooth, flawless navigation; heavy work in background
- Arabic-first experience with dialect voice

## Build stages
1. App shell: chats, agents, avatars, themes, settings
2. Provider linking and model fallback chain
3. Terminal and task execution view
4. Accessibility phone tools: read screen, tap, type, open apps
5. Floating bubble overlay
6. Live voice call
7. Routines, notifications, background mode
