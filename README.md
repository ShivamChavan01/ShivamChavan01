## Hey, I'm Shivam

Full stack dev in Bengaluru. Java and Spring/Micronaut at the day job, and on the side I build tools for AI agents and for people who work with them.

I use Claude Code every day, usually two sessions at once, and most of what's below started as something I wanted for my own workflow.

### Things I've built

**[Cutroom](https://github.com/ShivamChavan01/cutroom)** · TypeScript, React, Vite
Version control for video edits, in the browser. Branch a cut, try something, merge it back. The merge engine works on time ranges, so it catches two shots fighting over the same second even when different clips were changed. About 3,000 tests.
[Try the demo](https://cutroom-editor.vercel.app/?demo=1)

**[VoiceScope](https://github.com/ShivamChavan01/voiceScope)** · Python, FastAPI
Catches hallucinations in voice AI calls, like an agent promising a refund policy that doesn't exist. Transcribe, analyze against your knowledge base, then a deterministic validation harness checks the LLM's output instead of trusting another LLM call. Ships as a pip CLI.
[Live](https://voice-scope.vercel.app)

**[MCP Foundry](https://github.com/ShivamChavan01/MCP_Foundry)** · Python, FastMCP
Give it an OpenAPI spec and it builds an MCP server, runs real agent prompts against a mock of the API, repairs the tools that do badly, and tests again before registering it.
[Demo video](https://youtu.be/vRT6zaGCySg)

**[opencode-terminal](https://github.com/ShivamChavan01/opencode-terminal)** · TypeScript, npm
OpenCode plugin that gives the agent real terminals: persistent TTYs, REPLs, long running processes, stdin, and killing whole process trees. Works on macOS, Windows and Linux.

**[voicecli](https://github.com/ShivamChavan01/voicecli)** · Python, faster-whisper
Push-to-talk for terminal agents. Hold Ctrl+Space, talk, and it types into Claude Code, OpenCode, Codex or Aider. Replies get read back to you. Runs fully offline.

**[openagent](https://github.com/ShivamChavan01/agent-platform)** · Python, FastAPI, PostgreSQL
Multi-tenant chatbot platform with token streaming, live reasoning, RAG over uploaded docs, and fallback across LLM providers. 120 tests.
[Live](https://agent-platform-popb.onrender.com)

**[AutoAce](https://github.com/ShivamChavan01/autoace-voice-tone-classifier)** · Python
Classifies call center audio for tone, background noise and audio quality while staying under $0.003 per audio minute. Local DSP for the cheap signals, hosted models only where they're needed.

**[supabase-lingo](https://github.com/ShivamChavan01/supabase-lingo)** · TypeScript, npm
Mark a Supabase column as translatable and its content gets translated as rows change, using Postgres triggers and edge functions.

**[promptarchitect-mcp](https://github.com/ShivamChavan01/promptarchitect-mcp)** · Python
MCP server that helps you write a better prompt by asking you questions first.

### Open source

- **[Eclipse JKube](https://github.com/eclipse-jkube/jkube)**: about 10 months of contributions across many modules, mostly fixing flaky tests and making CI reliable
- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)**: added search for the Roles entity in the permissions UI (PR #27602)
- Hacktoberfest 2024

### What I use

Java, Spring Boot, Micronaut, Kafka, Python, FastAPI, TypeScript, React, Angular, MongoDB, PostgreSQL, Docker. For AI work: Claude Code, OpenCode, MCP, and whatever LLM API fits the job.

### Reach me

[LinkedIn](https://linkedin.com/in/ShivamChavan01) · shivamrc189@gmail.com
