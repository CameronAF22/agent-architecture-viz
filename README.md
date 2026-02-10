# Claude Code Agent Architecture Visualization

Interactive 3D visualization of Claude Code's agent skills, sub-agents, and agent teams architecture built with Three.js.

## Live Demo

https://cameronaf22.github.io/agent-architecture-viz/

## Features

- **3D interactive scene** with Three.js + bloom post-processing
- **Three architectural layers**: Skills (upper), Sub-Agents (middle), Agent Teams (lower)
- **Animated data flow particles** along curved connections
- **Click any node** for detailed info panel with descriptions, tools, and connections
- **Layer filters** to isolate Sub-Agents, Skills, or Teams
- **Auto-rotate** and orbit controls for exploration

## Architecture Visualized

- **Central Hub**: Main Claude Code Session
- **Built-in Sub-Agents**: Explore, Plan, General-Purpose, Bash, Claude Code Guide, Statusline
- **Custom Sub-Agents**: Code Reviewer, Debugger (configurable examples)
- **Skills**: Enterprise > Personal > Project > Plugin (priority hierarchy)
- **Skill Execution**: Inline vs. Forked (context: fork)
- **Agent Teams**: Team Lead, Teammates, Shared Task List, Mailbox
- **Tools**: Read, Write, Bash, MCP Servers

## Controls

| Action | Input |
|--------|-------|
| Orbit | Click + Drag |
| Zoom | Scroll |
| Select node | Click |
| Close panel | Esc |
| Filter layers | Sidebar buttons |
