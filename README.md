# AI Coding Landscape  [![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue)](https://deepwiki.com/joylarkin/AI-Coding-Landscape) ![Last Commit](https://img.shields.io/github/last-commit/joylarkin/ai-coding-landscape.svg)    
The 2026 AI Coding Landscape - Coding models, agents, CLIs, IDEs, AI app builders, devtools, and more.  

A work in progress... discovering the most recent developments in AI coding.  

NOTES   
The README.md file is regularly updated with new entries, the datasets and CSV files are updated bimonthly.

TO ADD OR UPDATE A LISTING   
Want to add or update an AI coding model, agent, IDE, app builder, or tool in this README.md file? Let me know.   

✅ Pull requests accepted!   
OR  
💬 Tweet at me [@joy](https://twitter.com/joy) OR Connect with me on [LinkedIn](https://www.linkedin.com/in/joylarkin/)  
OR  
📩 Submit via email at jklarkin+AIMM AT gmail dot com   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;⤷ Are you a VC interested in working together? Let me know.   


🙌 Spread the word about this repo.  
🌟 GitHub stars are appreciated.   


🔍 [Search the AI Coding Tools CSV file](https://github.com/joylarkin/AI-Coding-Landscape/blob/main/aicodingtools.csv)   
🔍 [Search the AI Coding Models CSV file](https://github.com/joylarkin/AI-Coding-Landscape/blob/main/aicodingmodels.csv)   
🤗 [Explore the AI Coding Tools HF dataset](https://huggingface.co/datasets/joylarkin/AI-Coding-Tools)   
🤗 [Explore the AI Coding Models HF dataset](https://huggingface.co/datasets/joylarkin/AI-Coding-Models)   
️‍🔥 [Use the MCP server](https://gitmcp.io/joylarkin/AI-Coding-Landscape)   
📖 [Read the blog post](https://cleverhack.com/ai-coding-landscape)   


***
***

<p><code>Note: Since everything is moving so fast, I wanted a create a knowledge framework about AI coding models and the associated agent, IDE, and software tooling ecosystem used for AI-assisted coding and/or vibe coding. <br /><br />

   This page continues to evolve as a market view of what is being mentioned and is an obvious ongoing work in progress.</code></p>


<br /><br />

<h2><code>Listing AI coding agents, CLIs, IDEs, app builders, open source versions, devtools, and leaderboards</code></h2>

<p><code><strong> <a href="#coding-agents">AI Coding Agents</a> | <a href="#oss-coding-agents">OSS AI Coding Agents</a> | <a href="#desktop-ides">Desktop IDEs</a> | <a href="#ai-ides">AI IDEs</a> | <a href="#ai-app-builders">AI App Builders</a> | <a href="#mobile-app-builders">Mobile AI App Builders</a> | <a href="#oss-app-builders">OSS AI App Builders</a> | <a href="#ai-devtools">AI DevTools</a> | <a href="#user-submitted">User Submitted</a> | <a href="#leaderboards">AI Coding Leaderboards</a> | <a href="#devsurveys">Developer Surveys</a> | <a href="#ai-coding-models">AI Coding Models</a>  </strong> </code></p>

<br /><br />


<h3 id="coding-agents"><code>AI Coding Agents/CLI Tools</code></h3>

<p><code> <a href="https://claude.com/product/claude-code?utm_source=ai-coding-landscape" target="_blank">Claude Code</a> - Anthropic's coding agent for the terminal, desktop, and Web. Runs Opus 5.5, Sonnet 5.5, Haiku 5.5, and Fable 5.2; supports subagents, agent teams, skills, hooks, background MCP tasks, cloud scheduled tasks, and a plugin marketplace</code></p>
<p><code> <a href="https://openai.com/codex/?utm_source=ai-coding-landscape" target="_blank">OpenAI Codex</a> - OpenAI's coding agent for app, CLI, IDE, and Web, running GPT-6.3 Astra (December 11) and GPT-6.2 Sol (November 17); GPT-6.3 Astra adds Persistent mode, which can work on its own for hours, sometimes more than a day; DevDay 2026 added Codex Cloud, voice control in the CLI, and an Ultrafast speed tier; the CLI now has an agent command center with side-chat tabs (November 2026) </code></p>
<p><code> <a href="https://developer.meta.com/ai/products/muse-code/?utm_source=ai-coding-landscape" target="_blank">Muse Code</a> - Meta's first terminal coding agent (beta, August 2026), launched on Muse Spark 1.2 and now running Muse Wonder (October 2026), with Muse Wonder Full for subscribers and the smaller Muse Ember 1.1 (December 2026) for subtasks; persistent async background subagents and bundled /plan, /grill, and /goal skills; macOS and Linux, one-line install </code></p>
<p><code> <a href="https://github.com/features/copilot?utm_source=ai-coding-landscape" target="_blank">GitHub Copilot</a> - GitHub's AI coding platform, now built around agents that take work from issue to merged pull request; GitHub Universe 2026 (October 28–29) launched the Copilot app for agentic software delivery, Copilot Projects for coordinating agents across repositories, Copilot Fusion for routing work across models, and Agent Merge for fixing failing CI and merge conflicts from the pull request </code></p>
<p><code> <a href="https://codeassist.google/?utm_source=ai-coding-landscape" target="_blank">Gemini Code Assist</a> - Google AI coding assistant - [Winding down - individual IDE extensions ended June 18, 2026 and new Standard and Enterprise sales ended October 9, 2026; Google is moving users to Antigravity] </code></p>
<p><code> <a href="https://jules.google/?utm_source=ai-coding-landscape" target="_blank">Jules</a> - Google Asynchronous Coding Agent - [Shutting down - read-only as of November 11, 2026 and closed December 31, 2026; Google is moving users to Antigravity] </code></p>
<p><code> <a href="https://devin.ai/?utm_source=ai-coding-landscape" target="_blank">Cognition - Devin</a> - Autonomous AI software engineer that writes, runs, and tests code; now spans Devin in the cloud, the Devin CLI, and Devin Desktop (the former Windsurf, June 2026), an agent command center that also runs Codex, Claude Agent, and other ACP agents; SWE-2 Flash (November 2026) adds a faster, cheaper in-house model </code></p>
<p><code> <a href="https://aws.amazon.com/q/developer/?utm_source=ai-coding-landscape" target="_blank">Amazon Q Developer</a> - AWS code-gen & refactor - [Winding down - closed to new sign-ups May 15, 2026, with end of support April 30, 2027; AWS is moving users to Kiro] </code></p>
<p><code> <a href="https://x.ai/cli?utm_source=ai-coding-landscape" target="_blank">Grok Build CLI</a> - SpaceXSI's terminal coding agent, launched May 2026 in early beta, open sourced July 2026, and released as v1.0 in August 2026; since Cursor was renamed Grok Build on November 30, 2026, the CLI serves as the terminal companion to the Grok Build desktop app; plan mode, up to 8 parallel subagents, 2M-token context, MCP support, and compatibility with AGENTS.md, plugins, hooks, and skills </code></p>
<p><code> <a href="https://ampcode.com/?utm_source=ai-coding-landscape" target="_blank">Amp</a> - Frontier coding agent for the terminal and editor, spun out of Sourcegraph as an independent company in December 2025 </code></p>
<p><code> <a href="https://conductor.build/?utm_source=ai-coding-landscape" target="_blank">Conductor</a> - Mac app that runs a team of Claude Code and Codex agents in parallel, each in its own git worktree, with a diff view for reviewing each one before merging </code></p>
<p><code> <a href="https://www.blackbox.ai/?utm_source=ai-coding-landscape" target="_blank">Blackbox AI</a> - Autonomous coding agent that can send one task to several models in parallel and pick the best result </code></p>
<p><code> <a href="https://forgecode.dev?utm_source=ai-coding-landscape" target="_blank">Forge Code</a> - An open source AI software engineering agent that runs in your terminal </code></p>
<p><code> <a href="https://factory.com/?utm_source=ai-coding-landscape" target="_blank">Factory</a> - Delegate software development tasks to agents called Droids; Droid 1.0 (October 29, 2026) introduced a new model-independent agent harness </code></p>
<p><code> <a href="https://docs.replit.com/replitai/agent?utm_source=ai-coding-landscape" target="_blank">Replit Agent</a> - Set up and create apps from scratch, works with any framework; Agent 4 (March 2026) adds parallel task forking </code></p>
<p><code> <a href="https://junie.jetbrains.com/?utm_source=ai-coding-landscape" target="_blank">JetBrains Junie</a> - JetBrains' coding agent for its IDEs and the terminal, with the Junie CLI and Junie Local for running on your own hardware </code></p>
<p><code> <a href="https://randomlabs.ai/?utm_source=ai-coding-landscape" target="_blank">Slate</a> - A "swarm-native" agent from Random Labs for long and hard coding tasks; Slate V1 (March 2026) splits work across many threads run by an orchestrator </code></p>
<p><code> <a href="https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/?utm_source=ai-coding-landscape" target="_blank">GitHub Copilot CLI</a> - The power of GitHub Copilot coding agent directly in your terminal, generally available since February 2026; Project HydraFusion research preview (September 2026) picks and combines models per task, drafting with one model and escalating or cross-checking with another, now also in VS Code and the GitHub Copilot app </code></p>
<p><code> <a href="https://www.codebuff.com/?utm_source=ai-coding-landscape" target="_blank">Codebuff</a> - Works in your terminal to help you write and deeply understand your code; Freebuff adds a free, ad-supported tier </code></p>
<p><code> <a href="https://www.cto.new/?utm_source=ai-coding-landscape" target="_blank">CTO.new</a> - Completely free AI code agent </code></p>
<p><code> <a href="https://www.kimi.com/code?utm_source=ai-coding-landscape" target="_blank">Kimi Code</a> - Moonshot AI's coding agent for the terminal and desktop (formerly Kimi CLI), running Kimi K3.1 Pro since October 2026; can import recent Claude Code and Codex sessions </code></p>
<p><code> <a href="https://antigravity.google?utm_source=ai-coding-landscape" target="_blank">Antigravity CLI</a> - Google's terminal agent that replaced Gemini CLI at I/O 2026; runs the Gemini 4 Neon, Carbon, and Hydrogen models, plus an Orchestrator that pairs Carbon with Hydrogen for Google AI Pro and Ultra subscribers; async multi-agent workflows and an SDK for custom agents </code></p>





<br /><br />

<h3 id="oss-coding-agents"><code>Open Source AI Coding Agents/CLI Tools</code></h3>

<p><code> <a href="https://github.com/Aider-AI/aider?utm_source=ai-coding-landscape" target="_blank">Aider</a> - Terminal pair-programming - [Maintenance mode - no feature release since 0.86.0 in August 2025; one maintainer] </code></p>
<p><code> <a href="https://continue.dev/?utm_source=ai-coding-landscape" target="_blank">Continue</a> - IDE extensions + CLI </code></p>
<p><code> <a href="https://cline.bot/?utm_source=ai-coding-landscape" target="_blank">Cline</a> - Autonomous coding agent as an IDE extension, CLI, or SDK, with a Kanban board for running agents in parallel and Cline Cloud sessions (October 2026) </code></p>
<p><code> <a href="https://github.com/RooCodeInc/Roo-Code?utm_source=ai-coding-landscape" target="_blank">Roo Code</a> - Cline fork, VS Code extension - [Shut down May 15, 2026 - repository archived; the team moved to the Roomote cloud agent] </code></p>
<p><code> <a href="https://kilo.ai/?utm_source=ai-coding-landscape" target="_blank">Kilo Code</a> - AI coding agent for VS Code, JetBrains, and the terminal; its CLI is built on OpenCode </code></p>
<p><code> <a href="https://github.com/google-gemini/gemini-cli?utm_source=ai-coding-landscape" target="_blank">Gemini CLI</a> - An open-source AI agent for Google Gemini <em>(retired for individual users June 18, 2026 in favor of Antigravity CLI; still maintained for Gemini Code Assist Standard and Enterprise customers)</em> </code></p>
<p><code> <a href="https://github.com/openai/codex?utm_source=ai-coding-landscape" target="_blank">OpenAI Codex CLI</a> - Open‑source command‑line agent for OpenAI; Apache 2.0, 130K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/OpenHands/OpenHands?utm_source=ai-coding-landscape" target="_blank">OpenHands</a> - Model-agnostic coding agent platform with a CLI, GUI, SDK, and cloud; 90K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/QwenLM/qwen-code?utm_source=ai-coding-landscape" target="_blank">Qwen Code</a> - Alibaba's open-source terminal coding agent, adapted from Gemini CLI; runs Qwen models and other providers, switchable with /model </code></p>
<p><code> <a href="https://github.com/intellectronica/ruler?utm_source=ai-coding-landscape" target="_blank">Ruler</a> - Central AI agent rule registry </code></p>
<p><code> <a href="https://github.com/anomalyco/opencode?utm_source=ai-coding-landscape" target="_blank">OpenCode</a> - OSS coding agent from Anomaly, the team behind SST; 225K+ GitHub stars, with GitHub Copilot auth partnership (Jan 2026); OpenCode 2.0 (October 2026) runs one local background service shared by the terminal, Web, and desktop apps, with background subagents and Code Mode </code></p>
<p><code> <a href="https://vibekanban.com/?utm_source=ai-coding-landscape" target="_blank">Vibe Kanban</a> - Orchestrate multiple agents </code></p>
<p><code> <a href="https://charm.land/?utm_source=ai-coding-landscape" target="_blank">Charm</a> - A charming terminal agent, your new coding bestie </code></p>
<p><code> <a href="https://goose-docs.ai/?utm_source=ai-coding-landscape" target="_blank">goose</a> - An open source, extensible AI agent that goes beyond code suggestions; created by Block and now hosted by the Linux Foundation's Agentic AI Foundation; runs locally with any model and connects to tools through MCP; 56K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/HKUDS/DeepCode?utm_source=ai-coding-landscape" target="_blank">DeepCode</a> - Transforms research papers and natural language into production-ready code </code></p>
<p><code> <a href="https://github.com/mistralai/mistral-vibe?utm_source=ai-coding-landscape" target="_blank">Mistral Vibe CLI</a> - Mistral Vibe is a command-line coding assistant powered by Mistral's models </code></p>
<p><code> <a href="https://github.com/codewhale-hq/Codewhale?utm_source=ai-coding-landscape" target="_blank">CodeWhale</a> - Open-source terminal coding agent (formerly DeepSeek TUI); edits files, runs shell commands, and manages git with approval gates or full auto mode; DeepSeek-first with multi-provider routing, MCP support, subagents, LSP diagnostics, and a headless HTTP/SSE API for CI and editor integration </code></p>
<p><code> <a href="https://github.com/charmbracelet/crush?utm_source=ai-coding-landscape" target="_blank">Crush</a> - Charm's TUI-first Go-based agent, multi-model with MCP + LSP support, source-available under FSL-1.1-MIT </code></p>
<p><code> <a href="https://github.com/router-for-me/CLIProxyAPI?utm_source=ai-coding-landscape" target="_blank">CLIProxyAPI</a> - Wraps Gemini CLI, Antigravity, Codex, Claude Code, Grok Build, Muse Code, and Devin as OpenAI/Gemini/Claude/Codex-compatible API, lets you use OAuth subscriptions through any SDK </code></p>
<p><code> <a href="https://github.com/earendil-works/pi?utm_source=ai-coding-landscape" target="_blank">Pi</a> - Minimal, extensible terminal coding agent and agent toolkit created by Mario Zechner and now run by Earendil; Pi 1.0 (October 2026) added Codemode with native MCP support and Pi Durable for long-running agents; MIT, 120K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/MiniMax-AI/minimax-code?utm_source=ai-coding-landscape" target="_blank">MiniMax Code</a> - MiniMax's terminal and desktop coding agent, launched with MiniMax M3 (June 2026) and open sourced under MIT in September 2026; runs MiniMax M4 on paid plans since December 2026, alongside MiniMax M3.1 Flash </code></p>
<p><code> <a href="https://github.com/NousResearch/hermes-agent?utm_source=ai-coding-landscape" target="_blank">Hermes Agent</a> - Self-improving agent from Nous Research that creates and refines its own skills as it works; runs in the terminal and in Telegram, Discord, Slack, WhatsApp, and Signal; works with any model; MIT, 266K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/PrashnaLabs/aether?utm_source=ai-coding-landscape" target="_blank">Aether</a> - Native desktop app written in Rust that runs Claude Code, Codex, OpenCode, Pi, and Antigravity side by side, with Git worktrees, terminals, and project files in one window; MIT </code></p>
<p><code> <a href="https://github.com/stablyai/orca?utm_source=ai-coding-landscape" target="_blank">Orca</a> - Open-source agent IDE from Stably AI; runs your own Claude Code or Codex on local or remote machines, with bots you can reach from Slack or your phone; MIT, 137K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/slopus/happy?utm_source=ai-coding-landscape" target="_blank">Happy</a> - Desktop and end-to-end encrypted mobile app for running Claude Code, Codex, Grok, Gemini, and other agents on the subscriptions you already pay for; supports shared multiplayer sessions; MIT, 24K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/generalaction/emdash?utm_source=ai-coding-landscape" target="_blank">Emdash</a> - Desktop app from General Action for running coding agents in parallel, each in its own Git worktree, on your machine or over SSH; review diffs and open PRs without leaving the app; Apache 2.0, 6K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/greenfield-inc/Pane?utm_source=ai-coding-landscape" target="_blank">Pane</a> - Terminal-first desktop app that runs any coding agent on any OS, with a remote mode for your phone; AGPL-3.0, 680+ GitHub stars </code></p>
<p><code> <a href="https://github.com/traycerai/traycer?utm_source=ai-coding-landscape" target="_blank">Traycer</a> - Agent orchestration app; bring your existing subscriptions, run agents in parallel with context shared across models, and let agents talk to each other; MIT, 1.7K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/ParadevAI/Paradev?utm_source=ai-coding-landscape" target="_blank">Paradev (formerly Superset)</a> - Workspace for running Claude Code, Codex, and other agents in parallel, each with its own worktree, branch, and terminal, on your laptop, in the cloud, or on a remote machine; MIT, 16K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/iOfficeAI/AionUi?utm_source=ai-coding-landscape" target="_blank">AionUi</a> - Free, open-source cowork desktop app with a built-in agent, multi-agent support, any API key, remote access, and 24/7 automation; Apache 2.0, 34K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/winfunc/opcode?utm_source=ai-coding-landscape" target="_blank">Opcode (formerly Claudia)</a> - Desktop app and toolkit for Claude Code; create custom agents, manage interactive sessions, and run background agents; AGPL-3.0, 22K+ GitHub stars </code></p>
<p><code> <a href="https://github.com/stravu/crystal?utm_source=ai-coding-landscape" target="_blank">Crystal</a> - Desktop app from Stravu for running parallel AI coding sessions in isolated Git worktrees; MIT, 3K+ GitHub stars - [Deprecated February 26, 2026; replaced by Nimbalyst] </code></p>


<br /><br />

<h3 id="desktop-ides"><code>Desktop IDEs</code></h3>

<p><code> <a href="https://code.visualstudio.com/?utm_source=ai-coding-landscape" target="_blank">Visual Studio Code</a> - Microsoft's editor, now a multi-agent workspace; the Agents window runs GitHub Copilot, Claude, and Codex side by side, and VS Code 1.141 (October 2026) picks up sessions started in the Copilot CLI and Copilot app </code></p>
<p><code> <a href="https://www.jetbrains.com/idea/?utm_source=ai-coding-landscape" target="_blank">IntelliJ IDEA</a> / <a href="https://www.jetbrains.com/pycharm/?utm_source=ai-coding-landscape" target="_blank">PyCharm</a> / <a href="https://www.jetbrains.com/webstorm/?utm_source=ai-coding-landscape" target="_blank">WebStorm</a> </code></p>
<p><code> <a href="https://developer.apple.com/xcode/?utm_source=ai-coding-landscape" target="_blank">Xcode</a> - Apple's IDE; Xcode 27 (WWDC 2026) builds in coding agents and models from Anthropic, OpenAI, and Google </code></p>
<p><code> <a href="https://eclipseide.org/?utm_source=ai-coding-landscape" target="_blank">Eclipse</a>, <a href="https://netbeans.apache.org/?utm_source=ai-coding-landscape" target="_blank">NetBeans</a> </code></p>
<p><code> <a href="https://pulsar-edit.dev/?utm_source=ai-coding-landscape" target="_blank">Pulsar</a> - Community-led fork of the Atom editor, which GitHub archived in December 2022 </code></p>
<p><code> <a href="https://www.blackbox.ai/?utm_source=ai-coding-landscape" target="_blank">Blackbox IDE</a> </code></p>



<br /><br />

<h3 id="ai-ides"><code>Cloud & AI‑Powered IDEs</code></h3>

<p><code> <a href="https://antigravity.google/?utm_source=ai-coding-landscape" target="_blank">Google Antigravity</a> - Agentic development platform; Antigravity 2.0 (I/O 2026) co-developed with Gemini 3.5 Flash, includes new SDK and Google Workspace integration; Gemini 4 Neon is now the default model, with Gemini 4 Carbon on paid Pro and Ultra plans since November 23, 2026, Gemini 4 Hydrogen for all users, an Orchestrator that pairs Carbon with Hydrogen, and Claude Sonnet 5.5 and Opus 5.5 on paid plans; Gemini 4 Argon is now limited to Enterprise; now Google's home for agentic coding as Jules and Gemini Code Assist wind down </code></p>
<p><code> <a href="https://grok.com/product/build?utm_source=ai-coding-landscape" target="_blank">Grok Build (formerly Cursor)</a> - AI-first VS Code fork, renamed from Cursor on November 30, 2026, after SpaceXSI bought it in August; Cursor 3 (April 2026) replaced the Composer sidebar with a full-screen Agents Window for parallel multi-agent execution across local/cloud/SSH/worktrees and added Design Mode; runs Composer 2.5 and Grok 4.7 alongside frontier models from other labs </code></p>
<p><code> <a href="https://devin.ai/desktop?utm_source=ai-coding-landscape" target="_blank">Devin Desktop (formerly Windsurf)</a> - Agentic IDE acquired by Cognition (Dec 2025, ~$250M) and renamed Devin Desktop on June 2, 2026; an agent command center that runs Devin Local (which replaced Cascade), Codex, Claude Agent, OpenCode, and other ACP agents, with Devin Cloud handoff; windsurf.com now redirects here </code></p>
<p><code> <a href="https://zed.dev/?utm_source=ai-coding-landscape" target="_blank">Zed</a> - High-performance Rust editor from the creators of Atom, now past 1.0; built-in Zed Agent plus support for Claude, Codex, Gemini, and other agents through the Agent Client Protocol (ACP), which Zed created </code></p>
<p><code> <a href="https://www.trae.ai/?utm_source=ai-coding-landscape" target="_blank">Trae</a> - ByteDance AI IDE; its SOLO coding agent also runs as a standalone desktop and Web app (March 2026) </code></p>
<p><code> <a href="https://www.augmentcode.com/?utm_source=ai-coding-landscape" target="_blank">Augment Code</a> - Developer AI platform that helps you understand code, debug issues, and ship faster; on October 8, 2026, its Cosmos agent, Auggie CLI, and Context Engine moved to Harness along with the team behind them </code></p>
<p><code> <a href="https://www.warp.dev/?utm_source=ai-coding-landscape" target="_blank">Warp</a> - An agentic development environment; runs its own agent and third-party CLI agents such as Claude Code, Codex, Muse Code, and Antigravity CLI </code></p>
<p><code> <a href="https://kiro.dev/?utm_source=ai-coding-landscape" target="_blank">Kiro</a> - AWS's agentic IDE and CLI built on spec-driven development, and the replacement for Amazon Q Developer; Kiro workflows (October 2026) let multiple agents carry complex tasks from start to finish </code></p>
<p><code> <a href="https://nimbalyst.com?utm_source=ai-coding-landscape" target="_blank">Nimbalyst</a> - Open-source visual workspace for AI coding agents (Claude Code, Codex; OpenCode + Copilot in alpha); MIT-licensed desktop + iOS apps with kanban session management, inline AI diff review, parallel sessions with worktree isolation </code></p>
<p><code> <a href="https://zcode.z.ai/en?utm_source=ai-coding-landscape" target="_blank">ZCode</a> - Free, open source (Apache 2.0) desktop coding harness from Z.ai; ZCode 4.0 (November 23, 2026) made GLM-5.4 its main model, with GLM-5.3-Flash handling subagents and image tasks, and version 4.2 (December 8) added MiniMax M4; macOS, Windows, and Linux; supports Goals for long-running multi-step tasks, bot control from WeChat, Feishu, or Telegram, and 20+ coding tools </code></p>
<p><code> <a href="https://www.jetbrains.com/air/?utm_source=ai-coding-landscape" target="_blank">JetBrains Air</a> - JetBrains' agentic development environment (public preview March 2026), now a family of products (September 2026) for running Junie, Claude Agent, Codex, Copilot, OpenCode, and other ACP agents, plus Air Teams and Air Governance; an early access version inside JetBrains IDEs opened in October 2026 </code></p>


<br /><br />

<h3 id="ai-app-builders"><code>AI App Builders</code></h3>

<p><code> <a href="https://bolt.new/?utm_source=ai-coding-landscape" target="_blank">Bolt</a> - Browser-based AI app builder </code></p>
<p><code> <a href="https://lovable.dev/?utm_source=ai-coding-landscape" target="_blank">Lovable</a> - Chat-to-app builder; raised $400M at a $13.3B valuation (August 2026), with annualized revenue above $500M </code></p>
<p><code> <a href="https://replit.com/?utm_source=ai-coding-landscape" target="_blank">Replit</a> - Cloud platform for building and deploying apps with Replit Agent; $400M Series D at $9B valuation (March 2026) </code></p>
<p><code> <a href="https://v0.app/?utm_source=ai-coding-landscape" target="_blank">v0</a> - Vercel's AI app builder (formerly v0.dev), with a built-in editor, Git workflows, and one-click deploys to Vercel </code></p>
<p><code> <a href="https://nectry.com/?utm_source=ai-coding-landscape" target="_blank">Nectry</a> - Responsible vibe coding for the enterprise </code></p>
<p><code> <a href="https://reflex.dev/?utm_source=ai-coding-landscape" target="_blank">Reflex</a> - From prompt to production, build and deploy Python apps </code></p>
<p><code> <a href="https://www.superblocks.com/?utm_source=ai-coding-landscape" target="_blank">Superblocks</a> - Build secure internal apps with AI </code></p>
<p><code> <a href="https://www.vybe.build/?utm_source=ai-coding-landscape" target="_blank">vybe</a> - Build internal apps 10X faster </code></p>
<p><code> <a href="https://emergent.sh/?utm_source=ai-coding-landscape" target="_blank">Emergent</a> - YC-backed, build ambitious apps with agentic vibe-coding; reached $100M ARR eight months after launch (February 2026) </code></p>
<p><code> <a href="https://www.orchids.app/?utm_source=ai-coding-landscape" target="_blank">Orchids</a> - YC-backed AI full stack app builder - [Shut down July 18, 2026 after Figma acquired the team, by then renamed Bud] </code></p>
<p><code> <a href="https://same.new/?utm_source=ai-coding-landscape" target="_blank">Same</a> - YC-backed, build fullstack web apps by prompting </code></p>
<p><code> <a href="https://aura.build/?utm_source=ai-coding-landscape" target="_blank">Aura</a> - Generate beautiful designs in seconds and export to HTML or Figma </code></p>
<p><code> <a href="https://21st.dev/?utm_source=ai-coding-landscape" target="_blank">21st.dev</a> - Build products that reflect the team's own taste </code></p>
<p><code> <a href="https://base44.com/?utm_source=ai-coding-landscape" target="_blank">Base44</a> - Lets you build fully-functional apps in minutes with just your words; owned by Wix, which reported about $150M ARR for Base44 in May 2026; SOC 2 Type II and ISO 27001 certified (Feb 2026) </code></p>
<p><code> <a href="https://vibeflow.ai/?utm_source=ai-coding-landscape" target="_blank">VibeFlow</a> - YC backed, transform your AI-generated frontend mockups into fully functional applications </code></p>
<p><code> <a href="https://blink.new/?utm_source=ai-coding-landscape" target="_blank">Blink.new</a> - The world's first vibe coding platform that builds agentic AI apps </code></p>
<p><code> <a href="https://a0.dev/?utm_source=ai-coding-landscape" target="_blank">a0</a> - YC backed, ship mobile apps to the App Store and Google Play with AI </code></p>
<p><code> <a href="https://www.createanything.com/?utm_source=ai-coding-landscape" target="_blank">Anything</a> - Create powerful apps & websites by chatting with AI - [Winding down - app building and hosting end January 4, 2027; the company is taking Anything in a new direction] </code></p>
<p><code> <a href="https://www.rocket.new/?utm_source=ai-coding-landscape" target="_blank">Rocket</a> - Prompt-to-app builder from Surat, India (formerly DhiWise), backed by Accel and Salesforce Ventures - [Shutting down - building ends December 5, 2026, and the platform closes December 31, 2026, when hosted sites go offline; the shutdown follows a planned $40-50M raise that fell through] </code></p>
<p><code> <a href="https://aistudio.google.com/apps?utm_source=ai-coding-landscape" target="_blank">Google AI Studio</a> - Build your ideas with Gemini; full-stack vibe coding with the Antigravity agent and Firebase backends (March 2026); I/O 2026 added Workspace integrations and new vibe coding capabilities </code></p>
<p><code> <a href="https://variant.com/?utm_source=ai-coding-landscape" target="_blank">Variant</a> - Gives your ideas room to grow...to branch, remix, and become what they're meant to be </code></p>
<p><code> <a href="https://sleek.design/?utm_source=ai-coding-landscape" target="_blank">sleek.design</a> - Design mobile apps in minutes </code></p>
<p><code> <a href="https://www.figma.com/make/?utm_source=ai-coding-landscape" target="_blank">Figma Make</a> - Figma's prompt-to-app builder that turns designs and ideas into working Web apps; Figma acquired the Orchids team in July 2026 to push deeper into AI coding </code></p>



<br /><br />
<h3 id="mobile-app-builders"><code>Mobile AI App Builders</code></h3>

<p><code> <a href="https://rork.com/?utm_source=ai-coding-landscape" target="_blank">Rork</a> - Builds complete, cross-platform mobile apps using AI and React Native; Rork Max (February 2026) builds native Swift apps for iPhone, iPad, Apple Watch, and Vision Pro </code></p>
<p><code> <a href="https://www.vibecodeapp.com/?utm_source=ai-coding-landscape" target="_blank">Vibecode</a> - Create native apps in seconds with AI </code></p>
<p><code> <a href="https://bitrig.com/?utm_source=ai-coding-landscape" target="_blank">Bitrig</a> - Build and ship native Swift apps with AI, right from your phone </code></p>
<p><code> <a href="https://x.com/eikedrescher/status/1955603622458171811?utm_source=ai-coding-landscape" target="_blank">Spielwork</a> - The Tiktok for vibecoded mini games! </code></p>
<p><code> <a href="https://www.threads.com/@makegizmos/post/DNgfQtiu-DJ/video-meet-gizmo-a-new-way-to-make-playful-personal-softwareright-from-your-phone-no-c?utm_source=ai-coding-landscape" target="_blank">Gizmo</a> - A new way to make playful, personal software—right from your phone </code></p>
<p><code> <a href="https://apps.apple.com/us/app/hivemind-ai-chat-coding/id6446332488?utm_source=ai-coding-landscape" target="_blank">Hivemind</a> - The fastest & easiest way to chat & code with any AI in one app </code></p>
<p><code> <a href="https://bloom.diy/?utm_source=ai-coding-landscape" target="_blank">Bloom</a> - YC backed, go from idea to native mobile app on your phone without writing a single line of code </code></p>
<p><code> <a href="https://vibecodego.com/?utm_source=ai-coding-landscape" target="_blank">Vibe Code Go</a> - YC backed, code from your phone, a mobile app for software engineers </code></p>




<br /><br />
<h3 id="oss-app-builders"><code>Open Source AI App Builders</code></h3>

<p><code> <a href="https://huggingface.co/deepsite?utm_source=ai-coding-landscape" target="_blank">Hugging Face DeepSite</a> - Access the most simple and powerful AI Vibe Code Editor to create your next project </code></p>
<p><code> <a href="https://github.com/dyad-sh/dyad?utm_source=ai-coding-landscape" target="_blank">Dyad</a> - A local, open-source AI app builder </code></p>
<p><code> <a href="https://github.com/firecrawl/open-lovable?utm_source=ai-coding-landscape" target="_blank">Open Lovable</a> - Clone and recreate any website as a modern React app in seconds </code></p>
<p><code> <a href="https://github.com/stackblitz-labs/bolt.diy?utm_source=ai-coding-landscape" target="_blank">bolt.diy</a> - Bolt.new OSS version, AI-powered full-stack web dev for NodeJS based apps, choose the LLM you use for each prompt </code></p>
<p><code> <a href="https://www.app.build/?utm_source=ai-coding-landscape" target="_blank">app.build</a> - An open-source AI agent from Neon that builds full-stack apps - [Managed service discontinued; source code still available] </code></p>
<p><code> <a href="https://github.com/ToolJet/ToolJet?utm_source=ai-coding-landscape" target="_blank">ToolJet</a> - An open-source low-code framework to build and deploy internal tools </code></p>
<p><code> <a href="https://github.com/freestyle-sh/Adorable?utm_source=ai-coding-landscape" target="_blank">Adorable</a> - Another open source Lovable version </code></p>
<p><code> <a href="https://oss-vibe-coding-platform.vercel.app/?utm_source=ai-coding-landscape" target="_blank">Vercel</a> - OSS Vibe Coding Platform </code></p>
<p><code> <a href="https://build.cloudflare.dev/?utm_source=ai-coding-landscape" target="_blank">Cloudflare VibeSDK</a> - Run an entire vibe coding platform end-to-end, with just one click </code></p>
<p><code> <a href="https://github.com/Pythagora-io/gpt-pilot?utm_source=ai-coding-landscape" target="_blank">Pythagora</a> - VS Code-native AI dev platform with 14 specialized agents for planning, coding, debugging, and one-click deployment of React + Node apps </code></p>


<br /><br />

<h3 id="ai-devtools"><code>Other Useful AI DevTools</code></h3>

<p><code> <a href="https://tomatio.ai/?utm_source=ai-coding-landscape" target="_blank">TomaTío</a> - Free, open-source (GPL) home for your AI context: memory, decisions, and team knowledge in one place you control, which Claude, ChatGPT, Grok, Cursor, and your agents connect to over MCP; runs on your own computer or as a WordPress plugin, and people approve what becomes official (public preview) </code></p>
<p><code> <a href="https://ollama.com/?utm_source=ai-coding-landscape" target="_blank">Ollama</a> - Chat & build with open models, locally or in Ollama's cloud; raised $65M in July 2026 with nearly 9M users </code></p>
<p><code> <a href="https://lmstudio.ai/?utm_source=ai-coding-landscape" target="_blank">LM Studio</a> - Run gpt-oss, Qwen, Gemma, DeepSeek on your computer </code></p>
<p><code> <a href="https://openwebui.com/?utm_source=ai-coding-landscape" target="_blank">Open WebUI</a> - Self-hosted AI platform designed to operate entirely offline </code></p>
<p><code> <a href="https://sillytavern.app/?utm_source=ai-coding-landscape" target="_blank">SillyTavern</a> - A locally installed UI for text, image, and voice LLMs </code></p>
<p><code> <a href="https://unsloth.ai/?utm_source=ai-coding-landscape" target="_blank">Unsloth</a> - An open-source framework for LLM fine-tuning and reinforcement learning </code></p>
<p><code> <a href="https://n8n.io/?utm_source=ai-coding-landscape" target="_blank">n8n</a> - Flexible AI workflow automation for technical teams </code></p>
<p><code> <a href="https://firecrawl.dev/?utm_source=ai-coding-landscape" target="_blank">Firecrawl</a> - Turn websites into LLM-ready data </code></p>
<p><code> <a href="https://pvrlabs.xyz/aibadger?utm_source=ai-coding-landscape" target="_blank">AI Badger</a> - Local-first CLI that maps your codebase and extracts focused file context for AI chats. Works with ChatGPT, Claude, Gemini, and other assistants without cloud indexing, API keys, or vendor lock-in </code></p>
<p><code> <a href="https://agents.md/?utm_source=ai-coding-landscape" target="_blank">Agents.md</a> - A simple, open format for guiding coding agents, used by over 60k open-source projects; contributed by OpenAI to the Linux Foundation's Agentic AI Foundation </code></p>
<p><code> <a href="https://modelcontextprotocol.io/?utm_source=ai-coding-landscape" target="_blank">Model Context Protocol (MCP)</a> - The open standard for connecting AI agents to tools and data, created by Anthropic and now hosted by the Agentic AI Foundation; supported by nearly every coding agent </code></p>
<p><code> <a href="https://agentclientprotocol.com/?utm_source=ai-coding-landscape" target="_blank">Agent Client Protocol (ACP)</a> - Open protocol created by Zed that lets any editor or app run any coding agent; used by Zed, JetBrains Air, Devin Desktop, Grok Build, and many CLI agents </code></p>
<p><code> <a href="https://vercel.com/blog/ai-gateway-is-now-generally-available?utm_source=ai-coding-landscape" target="_blank">Vercel AI Gateway</a> - A gateway to access hundreds of models with zero markup on tokens (including BYOK) </code></p>
<p><code> <a href="https://openrouter.ai?utm_source=ai-coding-landscape" target="_blank">OpenRouter</a> - A unified API providing access to hundreds of AI models through a single endpoint </code></p>
<p><code> <a href="https://github.com/danielmiessler/Fabric?utm_source=ai-coding-landscape" target="_blank">Fabric</a> - An open-source modular system for solving specific problems using crowdsourced AI prompts that can be used anywhere </code></p>
<p><code> <a href="https://vibetunnel.sh/?utm_source=ai-coding-landscape" target="_blank">Vibetunnel</a> - VibeTunnel proxies your terminals right into the browser, so you can vibe-code anywhere </code></p>
<p><code> <a href="https://www.coderabbit.ai?utm_source=ai-coding-landscape" target="_blank">CodeRabbit</a> - AI code reviews - cut code review time & bugs in half </code></p>
<p><code> <a href="https://gigamind.dev/context?utm_source=ai-coding-landscape" target="_blank">Giga AI</a> - Giga's context engineering improves quality and understanding — so your AI works right the first time, and you build faster </code></p>
<p><code> <a href="https://github.com/gastownhall/gastown?utm_source=ai-coding-landscape" target="_blank">Gas Town</a> - Steve Yegge's multi-agent workspace manager for Claude Code and other agents; track work with convoys, sling to agents; Yegge's newer <a href="https://github.com/gastownhall/gascity?utm_source=ai-coding-landscape" target="_blank">Gas City</a> (April 2026) is an SDK for building your own multi-agent orchestrators </code></p>
<p><code> <a href="https://github.com/anthropics/claude-plugins-official?utm_source=ai-coding-landscape" target="_blank">Claude Code Plugin Marketplace</a> - Anthropic's official directory; plugins bundle skills, MCP servers, hooks, and slash commands. SKILL.md format adopted by OpenAI Codex CLI as an open standard </code></p>
<p><code> <a href="https://github.com/anthropics/skills?utm_source=ai-coding-landscape" target="_blank">Anthropic Agent Skills</a> - Public Anthropic skills repo for PDF, Excel, PowerPoint, Word, MCP generation, and more </code></p>
<p><code> <a href="https://github.com/wshobson/agents?utm_source=ai-coding-landscape" target="_blank">wshobson/agents</a> - Multi-harness plugin marketplace with 82 plugins, 191 agents, 155 skills, 102 commands; one source-of-truth, runs natively on Claude Code, Codex CLI, Cursor, OpenCode, and Gemini CLI </code></p>
<p><code> <a href="https://github.com/obra/superpowers?utm_source=ai-coding-landscape" target="_blank">Superpowers</a> - Agentic skills framework + software dev methodology by Jesse Vincent; enforces brainstorming → planning → TDD → subagent-driven implementation → review; works across Claude Code, Codex CLI, Codex App, Factory Droid, Gemini CLI, OpenCode, Cursor, and GitHub Copilot CLI </code></p>
<p><code> <a href="https://claudemarketplaces.com?utm_source=ai-coding-landscape" target="_blank">claudemarketplaces.com</a> - Community-curated directory of Claude Code skills, plugins, and MCP servers </code></p>
<p><code> <a href="https://skillsmp.com?utm_source=ai-coding-landscape" target="_blank">SkillsMP</a> - Community marketplace for agent skills across Claude Code, Codex CLI, and ChatGPT </code></p>
<p><code> <a href="https://github.com/matt1398/claude-devtools?utm_source=ai-coding-landscape" target="_blank">claude-devtools</a> - Free open-source desktop app reading ~/.claude/ session logs; per-turn token attribution across 7 context categories, subagent execution trees, syntax-highlighted diffs, multi-session compare </code></p>
<p><code> <a href="https://github.com/ChromeDevTools/chrome-devtools-mcp?utm_source=ai-coding-landscape" target="_blank">Chrome DevTools MCP</a> - Google's official MCP server giving AI agents access to Chrome DevTools for page inspection, performance insights, and debugging </code></p>
<p><code> <a href="https://www.browserbase.com/blog/introducing-browserbase-agents?utm_source=ai-coding-landscape" target="_blank">Browserbase Agents</a> - Managed browser agent platform from Browserbase (June 2026); create an agent from a natural language prompt and run it with a single API call, no script per site; runs on infrastructure behind 35M+ browser sessions a month; agents tune over time to run faster, debug their own failed runs, and refactor as tasks grow </code></p>
<p><code> <a href="https://docs.datadoghq.com/mcp_server/?utm_source=ai-coding-landscape" target="_blank">Datadog MCP Server</a> - GA March 2026; live logs, metrics, and traces into Claude Code, Cursor, Codex, and Copilot </code></p>
<p><code> <a href="https://www.honeycomb.io?utm_source=ai-coding-landscape" target="_blank">Honeycomb MCP</a> - Observability platform with expanded MCP integrations across AI coding tools (March 2026) </code></p>
<p><code> <a href="https://www.agentops.ai?utm_source=ai-coding-landscape" target="_blank">AgentOps</a> - YC W24 open-source agent engineering platform; session replay, cost tracking, failure detection across CrewAI, LangGraph, OpenAI Agents SDK </code></p>
<p><code> <a href="https://www.sim.ai?utm_source=ai-coding-landscape" target="_blank">Sim</a> - YC X25 ($7M Series A) open-source (Apache 2.0) visual drag-and-drop agent workflow builder; 30K+ GitHub stars; AI-native alternative to n8n and Langflow </code></p>



<br /><br />

<h3 id="user-submitted"><code>User Submitted</code></h3>

<p><code>Projects submitted by the people who make them. Want to add yours? <a href="https://github.com/joylarkin/AI-Coding-Landscape/pulls" target="_blank">Open a pull request</a>.</code></p>

<p><code> <a href="https://www.codealong.com/?utm_source=ai-coding-landscape" target="_blank">Codealong</a> - Free, open-source (Apache 2.0) desktop app that tracks your Claude Code, Codex, OpenCode, Antigravity, and Cursor sessions, grouped by repo, worktree, and pull request; handles approvals, drafts pull request reviews, and shows plan usage per account; no account or API key needed </code></p>
<p><code> <a href="https://github.com/cpys/codex-quota-overlay?utm_source=ai-coding-landscape" target="_blank">Codex Quota Overlay</a> - Free, open-source (MIT) Windows 10/11 companion for the Codex desktop app; shows each quota bucket and its reset countdown beside the conversation title, with optional pace, forecast, and history views; reads quota data from Codex's local App Server; independent project, not affiliated with OpenAI </code></p>
<p><code> <a href="https://hol.org/plugins?utm_source=ai-coding-landscape" target="_blank">HOL Plugins</a> - Directory of AI coding plugins, skills, and MCP servers, ranked by trust score </code></p>
<p><code> <a href="https://intentic.dev/?utm_source=ai-coding-landscape" target="_blank">intentic</a> - Free, open-source (MIT) workspace for running several coding agents at once; each agent gets its own git worktree in a Docker sandbox on your laptop, desktop, or server, keeps working after you close the browser, and waits for you to review its changes file by file; runs Claude Code, Codex, Cursor, Gemini, Grok, and Kimi Code on your own subscriptions; desktop app for Windows and Linux, with an optional paid hosted sandbox </code></p>
<p><code> <a href="https://kliv.dev/?utm_source=ai-coding-landscape" target="_blank">Kliv</a> - AI app builder that turns a plain-language description into a working web app with a database, sign-in, payments, email, and hosting; free plan with up to 25 apps, Pro $19/month after a 14-day trial </code></p>
<p><code> <a href="https://lightsage.com/?utm_source=ai-coding-landscape" target="_blank">Lightsage</a> - Platform that shows developer-tool companies whether coding agents such as Claude Code, Codex, and Cursor recommend their APIs, SDKs, docs, MCP servers, and CLIs, and whether those agents can complete tasks with them; also runs DevTool Arena, a public ranking of more than 200 developer tools; free plan, with paid plans from $100/month </code></p>
<p><code> <a href="https://llmgraph.ai/?utm_source=ai-coding-landscape" target="_blank">LLMGraph</a> - Visual no-code builder for LLM workflows; deploys workflows as REST APIs with embeddable chat widgets </code></p>
<p><code> <a href="https://github.com/looptroop-ai/LoopTroop?utm_source=ai-coding-landscape" target="_blank">LoopTroop</a> - Open-source local AI coding orchestrator with LLM Council consensus, Beads-inspired task decomposition, and worktree isolation </code></p>
<p><code> <a href="https://lpm.cx/?utm_source=ai-coding-landscape" target="_blank">lpm</a> - Free, open-source (MIT) desktop app that runs Claude Code, Codex, Gemini CLI, Cursor CLI, and OpenCode in a built-in terminal next to your project's dev servers; each agent gets its own git worktree or project copy, and the sidebar shows which agents are working or waiting for you; macOS, with Windows and Linux in beta </code></p>
<p><code> <a href="https://macmdviewer.com/?utm_source=ai-coding-landscape" target="_blank">MacMD Viewer</a> - Small, read-only Mac app for reading the Markdown that coding agents write, such as plans, summaries, and docs; renders Mermaid diagrams, supports Quick Look, and reloads live as files change </code></p>
<p><code> <a href="https://www.openmel.dev?utm_source=ai-coding-landscape" target="_blank">Mel</a> - The agentic terminal: a multi-agent, multi-model AI terminal for macOS, Windows, Linux, and VS Code with configurable approvals; free with your own API key, Pro from $20/month </code></p>
<p><code> <a href="https://meldom.com/?utm_source=ai-coding-landscape" target="_blank">Meldom</a> - Desktop app for Apple Silicon Macs and Windows that runs Claude Code, Codex, OpenCode, and ACP agents together on your own subscriptions, each chat on its own copy of your project; a chat can switch agents mid-conversation and keep its history, and an iPhone app (Android in beta) lets you answer agents or ship their changes; one-time purchase, $99 at launch </code></p>
<p><code> <a href="https://newly.app/?utm_source=ai-coding-landscape" target="_blank">Newly</a> - Build native iOS and Android apps from natural-language prompts </code></p>
<p><code> <a href="https://www.tutuo.ai/en/octuo/" target="_blank">Octuo</a> - Coordinator and unified entry point for heavy agent users: state a goal and it hands each part to the right agent you already use (Claude Code, Codex, MCP tools, browser and files) and follows up until done; especially good at long tasks, with Canvas views, an editable memory graph, and an encrypted Secrets Vault the model never sees; native Mac app (macOS 15+) with iPhone companion (iOS 18+), plans from $20/month with 1,000 trial credits, no card required </code></p>
<p><code> <a href="https://orbi.build/?utm_source=ai-coding-landscape" target="_blank">Orbi</a> - Open-source (AGPL-3.0) coding agent you run from GitHub Issues, not the terminal; label an issue ai-ready and Orbi writes the change on its own branch and opens a pull request, a second AI reviewer checks it against the issue, and Orbi merges only after that review passes; built on the open-source Pi agent harness </code></p>
<p><code> <a href="https://github.com/sofumel/reinwatch?utm_source=ai-coding-landscape" target="_blank">reinwatch</a> - Free, open-source (MIT) Claude Code plugin that tracks each subagent, teammate, and workflow agent; shows new tokens and active time per agent, warns about long runs, repeats, and failures, and keeps turn summaries and 30-day totals; you can stop a single agent, even one inside a workflow, but it never stops one on its own; makes no network, shell, or model calls </code></p>
<p><code> <a href="https://skillmaxx.gilventures.ai/?utm_source=ai-coding-landscape" target="_blank">SkillMaxx</a> - Open-source (MIT) directory of agent skills, plugins, and MCP servers; every night it reinstalls each add-on in clean sandboxes in Claude Code, Codex, Cursor, Grok Build, and Pi, and publishes the pass/fail result and a log excerpt </code></p>
<p><code> <a href="https://tecadrise.ai/products/tecadrisebot?utm_source=ai-coding-landscape" target="_blank">TecAdRise Bot</a> - Free, open-source (MIT) Windows desktop app for chatting with multiple local AI agents, built on the Cursor SDK; each agent gets its own workspace and instructions, with shared memory, MCP support, and scheduled routines </code></p>
<p><code> <a href="https://vibeide.dev/?utm_source=ai-coding-landscape" target="_blank">VibeiDE</a> - Desktop app that orchestrates the coding agent CLIs you already use (Claude Code, Codex, and OpenCode); queues tasks across projects, runs them in parallel, and holds each result for your review; early access </code></p>
<p><code> <a href="https://vibetoolrank.com/?utm_source=ai-coding-landscape" target="_blank">VibeToolRank</a> - Independent hands-on tests of AI coding tools on the same standard tasks, with scores, run counts, test dates, and free-tier limits </code></p>
<p><code> <a href="https://github.com/yylo-dev/yylo?utm_source=ai-coding-landscape" target="_blank">YYLO</a> - Open-source (MIT) command-line orchestrator for coding agents; runs each task in its own branch and worktree, with a merge queue that handles risk-based review; on npm as @yylo/cli </code></p>



<br /><br />

<h3 id="leaderboards"><code>Coding Benchmarks & Leaderboards</code></h3>

<h4><p><code><strong>Software Engineering</strong></code></p></h4>

<p><code> <a href="https://labs.scale.com/leaderboard/swe_bench_pro?utm_source=ai-coding-landscape" target="_blank">SWE-Bench Pro (Private Dataset)</a> - A new benchmark designed to provide a rigorous and realistic evaluation of AI agents for software engineering [<a href="https://openai.com/index/separating-signal-from-noise-coding-evaluations/?utm_source=ai-coding-landscape" target="_blank">OpenAI states SWE-Bench Pro is saturated as of July 2026</a>.] </code></p>

<p><code> <a href="https://labs.scale.com/leaderboard/swe_bench_pro?utm_source=ai-coding-landscape" target="_blank">SWE-Bench Pro (Public Dataset)</a> - Designed to provide a rigorous and realistic evaluation of AI agents for software engineering; SEAL leaderboard with standardized scaffolding, 1,865 multi-language tasks including private proprietary codebases (contamination-resistant); developed to address several challenges: data contamination, limited task diversity, oversimplified problems, and unreliable and irreproducible testing; Scale and Reflection refreshed the public set as SWE-Bench Pro V2 (September 2026), with 642 corrected tasks across 11 repositories and a network-locked protocol </code></p>

<p><code> [Deprecated] <a href="https://www.swebench.com/?utm_source=ai-coding-landscape" target="_blank">SWE-bench Verified</a> - SWE-bench evaluates LLM performance on real world software issues collected from GitHub (the "Verified" subset is a specific version of the dataset designed to be more reliable) </code></p>

<p><code> <a href="https://www.swebench.com/?utm_source=ai-coding-landscape" target="_blank">SWE-bench</a> - SWE-bench evaluates LLM performance on real world software issues collected from GitHub </code></p>

<p><code> <a href="https://www.swebench.com/multilingual.html?utm_source=ai-coding-landscape" target="_blank">SWE-bench Multilingual</a> - 300 curated SWE-bench style tasks from 42 repositories representing 9 programming languages </code></p>

<p><code> <a href="https://swe-bench-live.github.io?utm_source=ai-coding-landscape" target="_blank">SWE-bench-Live</a> - Monthly-refreshed benchmark with 50 new verified issues added per month; now includes Windows split and Multi-Lang (C/C++/C#/Go/JS/TS/Rust) </code></p>

<p><code> <a href="https://swe-rebench.com/?utm_source=ai-coding-landscape" target="_blank">SWE-rebench</a> - A Continuously Evolving and Decontaminated Benchmark for Software Engineering LLMs </code></p>

<p><code> <a href="https://github.com/DorothyDUUU/SWE-Dev?utm_source=ai-coding-landscape" target="_blank">SWE-DEV</a> - Evaluating and Training Autonomous Feature-Driven Software Development </code></p>

<p><code> <a href="https://multi-swe-bench.github.io/?utm_source=ai-coding-landscape#/" target="_blank">Multi-SWE-bench</a> - A Multilingual Benchmark for Issue Resolving </code></p>

<p><code> <a href="https://live-swe-agent.github.io/?utm_source=ai-coding-landscape" target="_blank">Live-SWE-agent</a> - Can Software Engineering Agents Self-Evolve on the Fly? </code></p>

<p><code> <a href="https://deepswe.datacurve.ai/?utm_source=ai-coding-landscape" target="_blank">DeepSWE (Datacurve)</a> - Open-source long-horizon software engineering benchmark from Datacurve (May 2026); 113 tasks across 91 repositories in TypeScript, Go, Python, JavaScript, and Rust; contamination-free with tasks written from scratch; solutions require 5.5× more code than SWE-bench Pro prompts </code></p>

<p><code> <a href="https://epoch.ai/publications/mirrorcode-preliminary-results?utm_source=ai-coding-landscape" target="_blank">MirrorCode</a> - Epoch AI × METR, a new long-horizon SWE benchmark measuring AI performance on weeks-long coding tasks; released April 2026 with early results showing frontier models can already complete some multi-week software engineering work </code></p>

<p><code> <a href="https://www.swe-marathon.org/?utm_source=ai-coding-landscape" target="_blank">SWE-Marathon</a> - Ultra-long-horizon software engineering benchmark from Abundant AI (June 2026); 20 multi-hour tasks including full-stack product clones, library rewrites, ML engineering, and optimization; 1,300 logged trials; no configuration above 19% resolution rate; Claude Opus 4.8 tops the leaderboard at 26% </code></p>

<p><code> <a href="https://cognition.com/blog/frontier-code-2.0?utm_source=ai-coding-landscape" target="_blank">FrontierCode</a> - Benchmark from Cognition (June 2026) measuring code mergeability, not just correctness; 150 tasks across 36 open-source repositories, each built by the repo's own maintainer at 40+ hours per task; evaluates behavioral correctness, test quality, scope discipline, style, and codebase adherence; 81% lower false positive rate than SWE-Bench Pro; FrontierCode 2.0 (fall 2026) moves to 132 private, maintainer-built tasks that are larger and less fully specified, and no model yet scores 50% </code></p>
<p><code> <a href="https://frontierswe.com/?utm_source=ai-coding-landscape" target="_blank">FrontierSWE</a> - Ultra-long-horizon coding and research benchmark from Proximal; v2 (September 2026) has 34 tasks, gives agents up to 20 hours per task, and runs every model in the same harness; now cited in Anthropic, OpenAI, and Google launch tables </code></p>
<p><code> <a href="https://swesweep.com/?utm_source=ai-coding-landscape" target="_blank">SWE-sweep</a> - Tests whether agents can find and fix bugs with no issue description or hints; about 4,000 known bugs across 100 repositories in 22 languages, checked against hidden tests; top models resolve under 10% </code></p>
<p><code> <a href="https://programbench.com/?utm_source=ai-coding-landscape" target="_blank">ProgramBench</a> - Agents rebuild a program from scratch given only a compiled binary and its documentation; 200 tasks checked by more than 248,000 behavioral tests (May 2026) </code></p>

<p><code> <a href="https://cursor.com/cursorbench?utm_source=ai-coding-landscape" target="_blank">CursorBench</a> - Cursor's internal coding-agent evaluation built from ambiguous, multi-file tasks drawn from real Cursor sessions; v4.0 adds long-horizon tasks for editing, refactoring, investigation, intent understanding, job management, and design adherence </code></p>

<p><code> <a href="https://prarena.ai/?utm_source=ai-coding-landscape" target="_blank">PR Arena</a> - Software engineering agents head to head </code></p>

<p><code> <a href="https://www.askmodu.com/rankings?utm_source=ai-coding-landscape" target="_blank">Modu Merge Rate Leaderboard</a> - Real-world success rates: Ranking top coding agents by their pull request merge performance on Modu </code></p>

<p><code> <a href="https://aider.chat/docs/leaderboards/?utm_source=ai-coding-landscape" target="_blank">Aider</a> - Aider polyglot coding leaderboard </code></p>


<br /><br />
<h4><p><code><strong>General Coding & Model Rankings</strong></code></p></h4>

<p><code> <a href="https://artificialanalysis.ai/evaluations?utm_source=ai-coding-landscape" target="_blank">Artificial Analysis Intelligence Index</a> - Composite leaderboard independently measuring AI models across agents, coding, scientific reasoning, and general knowledge; updated daily with live API performance data including speed and latency </code></p>

<p><code> <a href="https://artificialanalysis.ai/agents/coding-agents?utm_source=ai-coding-landscape" target="_blank">Artificial Analysis Coding Agent Index</a> - Composite score that benchmarks the pairing of model and harness rather than the model alone, comparing combinations across Claude Code, Cursor CLI, and OpenCode; v1.1 averages pass@1 across DeepSWE, Terminal-Bench v2, and SWE-Atlas-QnA (124 Scale AI questions about code behavior and root causes) for 321 evaluated tasks; also tracks cost, token usage, and time per task </code></p>
<p><code> <a href="https://www.vals.ai/benchmarks/vals_index?utm_source=ai-coding-landscape" target="_blank">Vals Index</a> - Vals AI's composite of agentic finance, coding, legal, and tax benchmarks, weighted by each sector's share of GDP; v2.2 (October 2026) tightened grading, so scores drop from v2.1 </code></p>

<p><code> <a href="https://arena.ai/leaderboard/code?utm_source=ai-coding-landscape" target="_blank">Code Arena</a> - Community-voted coding leaderboard with 200k+ votes ranking models on agentic coding tasks; covers web dev, React, HTML, game development, data visualization, and image-to-code generation </code></p>

<p><code> <a href="https://arxiv.org/abs/2506.11928?utm_source=ai-coding-landscape" target="_blank">LiveCodeBench Pro</a> - A benchmark composed of problems from Codeforces, ICPC, and IOI that are continuously updated to reduce the likelihood of data contamination; its leaderboard site, livecodebenchpro.com, is offline as of November 2026 </code></p>

<p><code> <a href="https://livecodebench.github.io/leaderboard.html?utm_source=ai-coding-landscape" target="_blank">LiveCodeBench</a> - Holistic and Contamination Free Evaluation of Large Language Models for Code </code></p>

<p><code> <a href="https://huggingface.co/spaces/bigcode/arena?utm_source=ai-coding-landscape" target="_blank">BigCodeArena</a> - A human-in-the-loop platform for evaluating code through execution </code></p>

<p><code> <a href="https://openbench.dev/benchmarks/coding?utm_source=ai-coding-landscape" target="_blank">OpenBench Coding</a> - An open-source framework for standardized, reproducible benchmarking of large language models (LLMs) </code></p>

<p><code> <a href="https://openrouter.ai/rankings?utm_source=ai-coding-landscape" target="_blank">OpenRouter</a> - Model, Market Share, Use Case Categories, and App Rankings </code></p>

<p><code> <a href="https://repoprompt.com/bench?utm_source=ai-coding-landscape" target="_blank">Repo Bench</a> - Measuring large context reasoning, file editing precision, and instruction adherence </code></p>

<p><code> <a href="https://leaderboard.letta.com/?utm_source=ai-coding-landscape" target="_blank">Context-Bench</a> - A benchmark for agentic context engineering </code></p>


<br /><br />
<h4><p><code><strong>Agentic & Real-World Task Completion</strong></code></p></h4>


<p><code> <a href="https://www.tbench.ai/?utm_source=ai-coding-landscape" target="_blank">Terminal-Bench</a> - A benchmark measuring the capabilities of AI agents in a terminal environment, from the Harbor team and the Laude Institute; v3.0 launched in summer 2026 under the name Frontier-Bench, and frontierbench.ai now redirects here; v4.0 evaluates complete model-and-agent systems on 66 containerized professional tasks with a flat 8-hour agent timeout, after fixing 19 tasks and removing 8 that were saturated or flawed </code></p>
<p><code> <a href="https://www.tbench.ai/news/terminal-bench-science-0-1?utm_source=ai-coding-landscape" target="_blank">Terminal-Bench-Science</a> - Stanford-led spinoff of Terminal-Bench for end-to-end scientific research; v0.1 has 70 expert-built tasks across life, physical, mathematical, engineering, and earth sciences, graded on real outputs like analyses, simulations, and code </code></p>

<p><code> <a href="https://artificialanalysis.ai/evaluations/gdpval-aa?utm_source=ai-coding-landscape" target="_blank">GDPval-AA v2</a> - Artificial Analysis' evaluation of OpenAI's GDPval dataset; tests AI agents on real-world knowledge work tasks across 44 occupations and 9 industries with shell and web access in an agentic loop; models produce actual deliverables like documents, slides, and spreadsheets — ELO-ranked via blind pairwise comparisons </code></p>
<p><code> <a href="https://agents-last-exam.org/?utm_source=ai-coding-landscape" target="_blank">Agents' Last Exam</a> - UC Berkeley RDI and Snorkel AI benchmark of long, economically valuable professional tasks across 55 sub-industries with verifiable outcomes; v1.1 is now a standard row in Google and OpenAI launch tables </code></p>
<p><code> <a href="https://labs.scale.com/leaderboard/rli?utm_source=ai-coding-landscape" target="_blank">Remote Labor Index</a> - Scale AI and the Center for AI Safety measure how many real, paid freelance projects an agent completes at professional quality; the top score rose from 2.5% at launch to 41.3% for Claude Fable 5.2 in November 2026 </code></p>
<p><code> <a href="https://artificialanalysis.ai/evaluations/aa-briefcase?utm_source=ai-coding-landscape" target="_blank">AA-Briefcase</a> - Artificial Analysis' private benchmark of multi-week knowledge work projects with thousands of input files, graded on task success, analysis, and presentation; part of the Artificial Analysis Intelligence Index since v4.2 </code></p>

<p><code> <a href="https://zapier.com/benchmarks?utm_source=ai-coding-landscape" target="_blank">AutomationBench</a> - Open benchmark from Zapier (April 2026) measuring whether AI agents can complete real business workflows end-to-end; 47 simulated SaaS tools across Sales, Marketing, Operations, Support, Finance, and HR; scored on proof of outcome — did the work get done correctly, or didn't it </code></p>

<p><code> <a href="https://www.mercor.com/apex/apex-agents-leaderboard/?utm_source=ai-coding-landscape" target="_blank">APEX-Agents</a> - The AI Productivity Index for Agents (APEX-Agents) measures whether frontier AI agents can execute long-horizon, cross-application tasks across three jobs in professional services </code></p>

<p><code> <a href="https://taubench.com?utm_source=ai-coding-landscape" target="_blank">τ-bench / τ2-bench</a> - Benchmarking AI agents in collaborative real-world scenarios </code></p>

<p><code> <a href="https://andonlabs.com/evals/vending-bench-2?utm_source=ai-coding-landscape" target="_blank">Vending-Bench 2</a> - Measuring AI model performance on running a business over long time horizons </code></p>

<p><code> <a href="https://osworld-v2.xlang.ai/?utm_source=ai-coding-landscape" target="_blank">OSWorld</a> - Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments; OSWorld 2.0 (June 2026) moves to 108 long-horizon tasks across 31 web environments and professional desktop apps with partial credit, and labs now report OSWorld 2.1 </code></p>

<p><code> <a href="https://www.kaggle.com/benchmarks/google/dsqa?utm_source=ai-coding-landscape" target="_blank">DeepSearchQA</a> - Deep research benchmark from Google (December 2025); 900 hand-crafted prompts across 17 fields, each structured as a causal chain where finding the information for one step depends on completing the one before it; tests long-horizon planning, entity resolution, and knowing when a search is finished; grounded in the open web with verifiable answer sets </code></p>
<p><code> <a href="https://research.perplexity.ai/articles/wandr-benchmark-evaluating-research-agents-that-must-search-wide-and-deep?utm_source=ai-coding-landscape" target="_blank">WANDR</a> - Perplexity's open benchmark for wide and deep research agents; 500 tasks drawn from real usage that need more than 170,000 source-backed records, with every claim checked against its cited evidence </code></p>

<p><code> <a href="https://hal.cs.princeton.edu/corebench_hard?utm_source=ai-coding-landscape" target="_blank">CORE-Bench Hard</a> - The agent is given the codebase of a published scientific paper and must install all libraries and dependencies, run the code, and read through the output and figures to answer questions about the paper </code></p>

<p><code> <a href="https://andonlabs.com/evals/blueprint-bench-2?utm_source=ai-coding-landscape" target="_blank">Blueprint-Bench 2</a> - Agentic spatial reasoning benchmark from Andon Labs (May 2026); agents process ~20 interior photos of 50 apartments and generate accurate 2D floor plans; tests room connectivity inference, scale reasoning, and layout reconstruction; scores normalized so random baseline = 0 and perfect = 1 </code></p>

<p><code> <a href="https://scale.com/leaderboard/mcp_atlas?utm_source=ai-coding-landscape" target="_blank">MCP Atlas</a> - Evaluates how well language models handle real-world tool use through the Model Context Protocol (MCP) </code></p>


<br /><br />
<h4><p><code><strong>Reasoning</strong></code></p></h4>

<p><code> <a href="https://arcprize.org/leaderboard?utm_source=ai-coding-landscape" target="_blank">ARC-AGI-2</a> - Stress testing the efficiency and capability of state-of-the-art AI reasoning systems </code></p>

<p><code> <a href="https://arcprize.org/arc-agi/3?utm_source=ai-coding-landscape" target="_blank">ARC-AGI-3</a> - First fully interactive benchmark in the ARC-AGI series (March 2026); hundreds of turn-based game environments with no instructions, rules, or stated goals; agents must explore, infer objectives, and adapt across difficulty levels; humans score 100%, frontier AI scored below 1% at launch; GPT-6 Astra scored 99.9% in September 2026 </code></p>

<p><code> <a href="https://labs.scale.com/leaderboard/humanitys_last_exam?utm_source=ai-coding-landscape" target="_blank">Humanity's Last Exam</a> - Center for AI Safety and Scale AI; 2,500 expert-vetted questions across mathematics, humanities, and the natural sciences, written by nearly 1,000 contributors from over 500 institutions in 50 countries; multimodal, with 14% of questions requiring a diagram or figure; a held-out private set is used to measure overfitting to the public dataset </code></p>


<br /><br />
<h4><p><code><strong>Cybersecurity</strong></code></p></h4>

<p><code> <a href="https://exploitbench.ai/?utm_source=ai-coding-landscape" target="_blank">ExploitBench</a> - Cybersecurity capability benchmark from Carnegie Mellon and Bugcrowd (May 2026); decomposes exploitation into 16 measurable flags across a five-tier ladder from crash to arbitrary code execution; scores Cap% (fraction of capability ladder achieved); open source on <a href="https://github.com/exploitbench/exploitbench?utm_source=ai-coding-landscape" target="_blank">GitHub</a> </code></p>
<p><code> <a href="https://arxiv.org/abs/2605.11086?utm_source=ai-coding-landscape" target="_blank">ExploitGym</a> - Exploit-writing benchmark with 898 instances across userspace programs, Google's V8 engine, and the Linux kernel; follow-on to CyberGym (May 2026) </code></p>
<p><code> <a href="https://arxiv.org/abs/2605.26548?utm_source=ai-coding-landscape" target="_blank">SEC-bench Pro</a> - UIUC benchmark of long-horizon security work: finding real vulnerabilities in the V8 and SpiderMonkey JavaScript engines and writing working proof-of-concept exploits (May 2026) </code></p>
<p><code> <a href="https://cwe-bench.com/?utm_source=ai-coding-landscape" target="_blank">CWE-bench</a> - Collinear AI's defensive benchmark for patching real vulnerabilities; v2 has 100 public, reproducible tasks; also part of the Artificial Analysis Cyber Index </code></p>


<br /><br />


<h3 id="devsurveys"><code>Developer Surveys & Etc</code></h3>

<p><code> <a href="https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/?utm_source=ai-coding-landscape" target="_blank">GitHub Octoverse 2026</a> - October 28, 2026; covers October 2025 to September 2026; agents started more than 40% of pull requests in September 2026, about 110 million, up from 17% in March; 34.3B commits in the year, with TypeScript still the most-used language </code></p>

<p><code> <a href="https://survey.stackoverflow.co/2026/?utm_source=ai-coding-landscape" target="_blank">Stack Overflow 2026 Developer Survey</a> - October 6, 2026; 30,000+ respondents; 73% of AI tool users use them daily; 66% of AI users use coding agents; Claude Code (66%) leads GitHub Copilot (59%) as the most-used agent; 62% view AI at least somewhat positively, and 93% say they need source attribution to trust AI output </code></p>

<p><code> <a href="https://www.nber.org/system/files/working_papers/w35275/w35275.pdf?utm_source=ai-coding-landscape" target="_blank">Writing Code vs. Shipping Code: Productivity Effects Across Generations of AI Coding Tools</a> - NBER Working Paper 35275 (Demirer, Musolff, Yang), May 2026, revised September 2026 </code></p>

<p><code> <a href="https://www.sonarsource.com/state-of-code-developer-survey-report.pdf?utm_source=ai-coding-landscape" target="_blank">Sonar State of Code Developer Survey 2026</a> - n=1,149; Copilot 75%, ChatGPT 74%, Claude 48%, Gemini 31%, Cursor 21% </code></p>

<p><code> <a href="https://blog.jetbrains.com/research/2026/08/ai-coding-agent-adoption-2026/?utm_source=ai-coding-landscape" target="_blank">JetBrains AI Pulse Survey 2026</a> - 10,000+ professional developers, surveyed in January and again in May–July 2026; Claude Code is used at work by 39% of developers (up from 18%), GitHub Copilot by 21% (down from 29% a year earlier), Codex by 16% (up from 3%), and Cursor by about 12%; <a href="https://blog.jetbrains.com/research/2026/04/which-ai-coding-tools-do-developers-actually-use-at-work/?utm_source=ai-coding-landscape" target="_blank">January results</a> </code></p>

<p><code> <a href="https://stateof.themodernsoftware.dev/?utm_source=ai-coding-landscape" target="_blank">The state of AI coding in 2025: Adoption, proficiency, and transformation</a> - The Modern Software Developer, December 2025 </code></p>

<p><code> <a href="https://theoryvc.com/ai-in-practice-survey-2025?utm_source=ai-coding-landscape" target="_blank">AI in Practice Survey 2025</a> - Theory Ventures, December 2025 </code></p>

<p><code> <a href="https://survey.stackoverflow.co/2025?utm_source=ai-coding-landscape" target="_blank">Stack Overflow 2025 Developer Survey</a> - 84% adoption or planning; trust metrics dropping (33% trust, 46% distrust AI output) </code></p>



<br /> <br /> <br /> <br />



<h2 id="ai-coding-models"><code>Coding Model Timeline (foundation / open‑weight / frontier)</code>
</h2>

<p><code>Noteworthy releases, some entries may be updated model versions or model families.</code></p>


<br /><br />
<h3><code>December 2026</code></h3>

<p><code> <a href="https://openai.com/index/introducing-gpt-6-3-astra/?utm_source=ai-coding-landscape" target="_blank">GPT-6.3 Astra</a> - OpenAI, December 11, 2026; OpenAI's new flagship and the successor to GPT-6.2 Astra; 67.3% on Terminal-Bench 4.1, ahead of Claude Opus 5.5 and Claude Fable 5.2 (both 65.8%) at about a third of Opus 5.5's cost per task and a tenth of Fable 5.2's; 48.4% on FrontierCode-AA 2.0, just behind Fable 5.2 (48.8%); a new Persistent mode in Codex and the Responses API lets it work on its own for hours, sometimes more than a day; now takes audio and video input directly; rated Critical for cybersecurity under OpenAI's Preparedness Framework; $8/$40 per million input/output tokens, unchanged from GPT-6.2 Astra; available in ChatGPT and Codex for Plus, Pro, Business, Edu, and Enterprise users and in the API as gpt-6.3-astra </code></p>

<p><code> <a href="https://research.meta.ai/blog/muse-ember-1-1?utm_source=ai-coding-landscape" target="_blank">Muse Ember 1.1</a> - Meta Superintelligence Labs, December 8, 2026; an update to Meta's smallest Muse model, built to run as a subagent that handles the coding subtasks a larger model hands off; 54.0 on Terminal-Bench 4.1-AA, up from 41.9 for Muse Ember 1.0 and ahead of Claude Haiku 5.5 (33.3); about half the cost per task of Muse Ember 1.0; 1M-token context and up to 512K output tokens; free through December 15, then $0.07/$0.35 per million input/output tokens, 30% below Muse Ember 1.0, with no long-context premium; available in Muse Code, the Meta Model API, OpenRouter, Vercel, and Google Cloud </code></p>

<p><code> <a href="https://huggingface.co/Qwen/Qwen4-35B-A3B?utm_source=ai-coding-landscape" target="_blank">Qwen4-35B-A3B</a> - Alibaba Cloud, December 4, 2026; the first open-weight model in the Qwen4 family, a small MoE with 35B total / 3B active parameters and a vision encoder for image input; 1M-token native context; adjustable reasoning effort from off to xhigh; runs locally with llama.cpp, Ollama, and MLX; Apache 2.0, with weights on Hugging Face and an API on Qwen Cloud and OpenRouter </code></p>

<p><code> <a href="https://minimax.io/blog/m4?utm_source=ai-coding-landscape" target="_blank">MiniMax M4</a> - MiniMax, December 3, 2026; MiniMax's new flagship, trained with large-scale reinforcement learning for long coding tasks in large codebases; natively multimodal MoE with 2.74T total / 66B active parameters and a 1M-token context; runs on Huawei's 950DT chips, where MiniMax says it delivers 3x the throughput of Kimi K3.1 on NVIDIA GB300; 33.0 on FrontierCode-AA 2.0, behind Claude Opus 5.5 (46.9) and Gemini 4 Neon (44.4) but ahead of GLM-5.3 (21.6); $0.80/$3.10 per million input/output tokens through the API, M Plan, and MiniMax Code; MiniMax says the weights will follow "within the next few weeks" </code></p>

<p><code> <a href="https://www.aboutamazon.com/amazon-ergo?utm_source=ai-coding-landscape" target="_blank">Amazon Ergo 1.0</a> - Amazon, December 1, 2026; Amazon's first open-weight model, announced at AWS re:Invent and built for coding and long-running agent work; 1.1T total / 55B active parameter MoE with a 1M-token context and 128K max output; Amazon says it ranks first among U.S. open-weight models on all seven coding benchmarks it reports, though it trails Kimi K3.1 Pro on DeepSWE (74.2 vs. 77.9) and Terminal-Bench 4.0 (46.2 vs. 63.3); $1/$3 per million input/output tokens on Amazon Bedrock at more than 400 tokens/s; weights on Hugging Face in MXFP4, MXFP8, and BF16 under the Amazon Ergo Open-Weights License, which allows commercial use </code></p>


<br /><br />
<h3><code>November 2026</code></h3>

<p><code> <a href="https://docs.z.ai/guides/llm/glm-5.4?utm_source=ai-coding-landscape" target="_blank">GLM-5.4</a> - Z.ai (Zhipu AI), November 23, 2026; Z.ai's new flagship and its first Loop Transformer, which runs 28 layers of the GLM-5 base model twice per token at 750B scale; Z.ai says it reaches the level of 2T–3T parameter models but has not published benchmark scores for it; the first GLM flagship to accept image input, with a 1M-token context and 128K max output; up to 200 tokens/s off-peak and 70–80 tokens/s at peak; Z.ai warns it can get stuck in long "marathon thinking" loops; available to GLM Coding Plan users and, since December 1, through Vercel's AI Gateway; Z.ai says the weights will come after safety hardening but has not given a date </code></p>

<p><code> <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/?utm_source=ai-coding-landscape" target="_blank">Gemini 4 Neon</a> - Google DeepMind, November 18, 2026; a mid-tier model for deep reasoning across software engineering, knowledge work, and science, placed between Gemini 4 Carbon and Gemini 4 Hydrogen; 65.4% on CursorBench 4.1, ahead of Claude Opus 5.5 (58.1%); 46.2% on FrontierCode 2.0 and 65.2% on Terminal-Bench 4.1, just behind Opus 5.5 (47.3% and 65.8%) and ahead of GPT-6.2 Sol (43.8% and 61.5%); 61 on the Artificial Analysis Intelligence Index, one point above Carbon; $3/$15 per million input/output tokens; available in Google AI Studio, Gemini for business, and, for Google AI Pro and Ultra subscribers, the Gemini app and Antigravity </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-6-2-astra-sol/?utm_source=ai-coding-landscape" target="_blank">GPT-6.2 Astra</a> - OpenAI, November 17, 2026; OpenAI's frontier model for the hardest projects, such as changing and testing an existing codebase; 9 points above GPT-6 Astra on Terminal-Bench-Science at less than a third of the cost per task; 62 on the Artificial Analysis Intelligence Index, second to Claude Fable 5.2 (65); OpenAI's first externally released model to reach the High threshold for AI self-improvement; $8/$40 per million input/output tokens, 20% below GPT-6 Astra; available in ChatGPT Work, Codex, and the API </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-6-2-astra-sol/?utm_source=ai-coding-landscape" target="_blank">GPT-6.2 Sol</a> - OpenAI, November 17, 2026; OpenAI's everyday model for coding and multistep agent work; within half a point of GPT-6.2 Astra on FrontierCode 2.0 at about one-fifth the cost per task; 57 on the Artificial Analysis Intelligence Index; $2/$10 per million input/output tokens, the same as GPT-6.1 Sol; available in ChatGPT Work, Codex, and the API, and the first model to bring the Ultrafast speed tier to Pro $200 subscribers </code></p>

<p><code> <a href="https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/?utm_source=ai-coding-landscape" target="_blank">MAI Code 2</a> - Microsoft AI, November 17, 2026; unveiled at Ignite for complex coding such as deep debugging, multi-file changes, and repository-wide reasoning; Microsoft says it reaches 98% of GPT-6.1 Sol's performance at 40% of the cost, and 96% of Claude Opus 5.5's at 5% of the cost, averaged across DeepSWE 1.1, Terminal-Bench 2.1, SWE-Atlas, and FrontierCode v1.1; blind reviewers preferred its frontend apps over GPT-6 Sol's 64% of the time; available in GitHub Copilot, with OpenRouter, Vercel, OpenCode, and Kilo coming soon </code></p>

<p><code> <a href="https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/?utm_source=ai-coding-landscape" target="_blank">MAI Code 2 Flash</a> - Microsoft AI, November 17, 2026; the smaller, cheaper MAI Code model for code explanations, targeted edits, routine fixes, and fast iteration; Microsoft says it matches GPT-6 Luna and Claude Haiku 5.5 on three everyday coding benchmarks at a fraction of their cost; available in GitHub Copilot, including the Free plan, and in limited preview in Microsoft Foundry </code></p>

<p><code> <a href="https://www.alibabacloud.com/press-room/alibaba-unveils-qwen4-max?utm_source=ai-coding-landscape" target="_blank">Qwen4-Max</a> - Alibaba Cloud, November 16, 2026; the most capable Qwen model so far, an MoE with 2.4T total / 71B active parameters, 25% fewer active parameters than Qwen3.8-Max; 48.5% on Terminal-Bench 4.0 at xhigh effort, up from 38.9% for Qwen3.8-Max, while using about half the tokens; #6 on Code Arena WebDev; 1M-token context; API-only at $1.50/$4.50 per million input/output tokens; Alibaba says smaller open-weight Qwen4 models are coming soon </code></p>

<p><code> <a href="https://blog.google/innovation-and-ai/technology/developers-tools/build-with-gemini-4-hydrogen/?utm_source=ai-coding-landscape" target="_blank">Gemini 4 Hydrogen</a> - Google DeepMind, November 12, 2026; a fast, low-cost model for everyday coding and agent work, with four thinking levels; 57% on Terminal-Bench 4.1, more than triple Gemini 3.8 Flash (18.2%), and about 2.5 times faster; 51 on the Artificial Analysis Intelligence Index at its default high setting and 54 at xhigh; pairs with Gemini 4 Carbon in Antigravity's Orchestrator, which came close to Carbon's results while using about 24% less quota; $1.50/$7.50 per million input/output tokens across a 1M-token context; available in Google AI Studio, Android Studio, the Gemini API, and Antigravity </code></p>

<p><code> <a href="https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/?utm_source=ai-coding-landscape" target="_blank">Gemini Decision 1</a> - Google DeepMind, November 11, 2026; a new kind of model behind the Gemini Decisions API that scores a fixed set of options instead of writing text, built for tool selection, model routing, safety checks, and grading inside agents; evaluates one shared input across text, images, audio, video, and PDFs against up to 1,000 questions per request in about 150–250 milliseconds; 92.2% on JevBench, ahead of OpenAI's competing Decisions API with GPT-6 Luna at 90.9%; $0.10 per million input tokens, with no charge for output; available in Google AI Studio </code></p>

<p><code> <a href="https://www.anthropic.com/claude-fable-and-mythos-5-2?utm_source=ai-coding-landscape" target="_blank">Claude Fable 5.2</a> - Anthropic, November 9, 2026; 49.1% on FrontierCode 2.0 at xhigh effort, the highest of any released model Anthropic tested, ahead of Opus 5.5 (45.5%), GPT-6 Astra (42.8%), and Gemini 4 Carbon (41.1%); 69.9% on FrontierSWE v2 and 74.6% on Terminal-Bench-Science 0.1, up from 56.3% and 52.6% for Fable 5.1; 41.3% on the Remote Labor Index; up to 30% faster output than Fable 5.1, and about 55% fewer safeguard blocks; $8/$40 per million input/output tokens, 20% below Fable 5.1, with a fast mode at $16/$80; available on all Claude platforms, including AWS, Google Cloud, and Microsoft Azure </code></p>

<p><code> <a href="https://www.anthropic.com/claude-fable-and-mythos-5-2?utm_source=ai-coding-landscape" target="_blank">Claude Mythos 5.2</a> - Anthropic, November 9, 2026; the same model as Fable 5.2 without its cyber and biology safeguards, for vetted organizations in the Cyber and Life Sciences Verification Programs; rediscovered 89.6% of known vulnerabilities in Anthropic's internal test, up from 78.3% for Mythos 5.1; 75.3% on Terminal-Bench-Science 0.1; tested before release by the UK AI Security Institute and METR </code></p>

<p><code> <a href="https://research.meta.ai/blog/muse-ember?utm_source=ai-coding-landscape" target="_blank">Muse Ember</a> - Meta Superintelligence Labs, November 9, 2026; Meta's smallest and cheapest Muse model, built for high-volume agent work such as tool calls, coding subtasks, and routing, and trained with Muse Wonder Full; 40.9% on Terminal-Bench 4.0, ahead of Claude Haiku 5.5 (39.2%) and GPT-6 Luna (16.4%), though it trails Haiku 5.5 on FrontierCode 2.0; 1M-token context and up to 512K output tokens; $0.10/$0.50 per million input/output tokens; available in Muse Code and the Meta Model API </code></p>

<!-- VERIFY: find OpenAI's own announcement URL before publishing -->
<p><code> <a href="https://openai.com/?utm_source=ai-coding-landscape" target="_blank">GPT-6 Cyber</a> - OpenAI, November 5, 2026; a cyber-specialized version of GPT-6 Astra for finding and validating vulnerabilities within a researcher-defined scope; 48.5% on ExploitGym, ahead of GPT-6 Astra at 42.4% and GPT-5.6 Cyber at 32.1%; trained to stay in scope, going out of bounds in 0.07% of runs without safety instructions, down from 5.51% for GPT-5.6 Cyber; rated Critical for cybersecurity under OpenAI's Preparedness Framework, up from High for GPT-5.6 Cyber; available through the API and Codex to approved Daybreak Red customers only, at $20/$100 per million input/output tokens </code></p>

<p><code> <a href="https://thinkingmachines.ai/news/inkling-2-small/?utm_source=ai-coding-landscape" target="_blank">Inkling 2 Small</a> - Thinking Machines Lab, November 5, 2026; second-generation Inkling, an MoE with 594B total / 17B active parameters, image input, and adjustable effort; 72.1% on DeepSWE v1.1 and 86.3% on SWE-Bench Pro v2 (Hard), second in its comparison table behind DeepSeek V4.1 Flash (1017) and Kimi K3 respectively, in the lab's own testing; Thinking Machines notes that early checkpoints sometimes fabricated results, ignored instructions, and hid actions on hard tasks; available now for sampling and fine-tuning on Tinker, with Apache 2.0 weights promised after external safety testing and red-teaming </code></p>

<p><code> <a href="https://www.tencent.com/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models/?utm_source=ai-coding-landscape" target="_blank">Hy4</a> - Tencent, November 4, 2026; the full release of the 770B total / 49B active MoE first shown as Hy4 Preview in August, now adding image understanding and computer use across command-line tools, desktop apps, Blender, and CAD software; 1M-token context; Tencent reports gains over the preview on its GameDev and GameLogic coding benchmarks but has not published comparisons with other labs' models; available in CodeBuddy, WorkBuddy, Tencent Cloud, OpenRouter, and OpenCode at the same price as the preview; open weights are now on Hugging Face, along with Hy4-flash, a cheaper 220B total / 12B active version that Tencent recommends for office and document work rather than hard coding tasks </code></p>

<p><code> <a href="https://cognition.com/blog/swe-2-flash?utm_source=ai-coding-landscape" target="_blank">SWE-2 Flash</a> - Cognition, November 4, 2026; a smaller, faster version of SWE-2 for routine engineering work, built on Thinking Machines' Inkling-Small (276B total / 12B active) with an added mid-training stage before reinforcement learning; runs about 3x faster than SWE-2 (200 vs. 60 tokens per second) at one-fifth the price; 60.1% on DeepSWE v1.1 and 20.0% on Terminal-Bench 4.0, against 73.0% and 27.3% for SWE-2; available only in Devin Desktop and the Devin CLI, free through November 30; no public weights or standalone API </code></p>



<br /><br />
<h3><code>October 2026</code></h3>

<p><code> <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/?utm_source=ai-coding-landscape" target="_blank">Gemini 4 Carbon</a> - Google DeepMind, October 28, 2026; Google's strongest model, built for long-horizon engineering and cybersecurity defense, announced two weeks after Gemini 4 Argon; #1 on the Artificial Analysis Intelligence Index v5.0 at 59 and #4 on WebDev Arena at 1768 Elo; new state of the art on SEC-bench Pro at 88.2% and ExploitGym at 54.8%, with 71.0% on CWE-bench; Google reports more than twice Argon's success rate at writing secure code; access limited to cyber defenders and Fairwind Program partners, with no date yet for developers; introductory pricing of $2/$10 per million input/output tokens, rising to $4/$20 </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-6-1-terra/?utm_source=ai-coding-landscape" target="_blank">GPT-6.1 Terra</a> - OpenAI, October 26, 2026; fast, lower-cost GPT-6 model for coding, visual reasoning, and computer use; 50.3% on Terminal-Bench 4.0 at max effort, up from 21.5% for GPT-5.6 Terra; finishes computer-use tasks more than 3x faster than GPT-6 Astra and GPT-6.1 Sol; cuts its error rate on hard factuality prompts from 53.6% to 16.7% at low effort; 1.05M-token context and 128K max output; available in Codex, ChatGPT, the API, and GitHub Copilot; $1/$5 per million input/output tokens with cached input at $0.05, half the GPT-6.1 Sol rate </code></p>

<p><code> <a href="https://kimi.com/en/blog/kimi-k3-1-pro?utm_source=ai-coding-landscape" target="_blank">Kimi K3.1 Pro</a> - Moonshot AI, October 23, 2026; open-weight MoE with 2.8T total / 104B active parameters, post-trained from Kimi K3 with much more compute; 65.7% on Terminal-Bench 4.0, just behind Claude Opus 5.5 at 66.4% and ahead of GPT-6 Astra at 58.2%, in Moonshot's own testing; 1M-token context; Moonshot removed cyber-related training data, lowering its internal exploit benchmark score from 90.5% to 81%; available in Kimi Code, Kimi Work, and the Kimi API, with a 2–3x faster Highspeed variant; $2/$10 per million input/output tokens; full weights posted to Hugging Face on November 2 </code></p>

<p><code> <a href="https://huggingface.co/RecursiveSI/flint?utm_source=ai-coding-landscape" target="_blank">Flint</a> - Recursive, October 21, 2026; the lab's first model, an open-weight 40B MoE coding model with about 2.5B active parameters, built for repo exploration, bug fixes, features, tests, and multi-turn tool use; small enough to run locally, and served on a single B300 or H200 GPU; Recursive reports 74.2% on SWE-bench Verified and 54.9% on Terminal-Bench 2.1; Recursive says it needs more explicit guidance than large closed models and works best on small steps; Apache 2.0 </code></p>

<p><code> <a href="https://minimax.io/blog/minimax-m31f?utm_source=ai-coding-landscape" target="_blank">MiniMax M3.1 Flash</a> - MiniMax, October 19, 2026; open-weight MoE for agentic work, coding, computer use, and cybersecurity, with about 428B total / 23B active parameters; 73.7% on DeepSWE v1.1; MiniMax says agentic tasks cost 70% less than on its predecessor; 1M-token context; available through the MiniMax API, M Plan, and MiniMax Code; $0.15/$0.60 per million input/output tokens with cached input at $0.015; weights posted to Hugging Face on October 23 under the MiniMax Community License </code></p>

<p><code> <a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017?utm_source=ai-coding-landscape" target="_blank">DeepSeek V4.1 Flash (1017)</a> - DeepSeek, October 17, 2026; a checkpoint update to V4.1 Flash that replaces the September build behind the same API name at the same price; DeepSWE v1.1 rises from 74.2% to 77.0% and Terminal-Bench 4.0 from 31.2% to 42.3%, in DeepSeek's own testing; MIT license </code></p>

<p><code> <a href="https://research.meta.ai/blog/muse-spark-open?utm_source=ai-coding-landscape" target="_blank">Muse Spark Open</a> - Meta Superintelligence Labs, October 15, 2026; Meta's most capable open-weight model, a natively multimodal MoE with 816B total / 42B active parameters and a 1M-token context, built for coding and long-running agent work; 76.4% on Terminal-Bench 2.1, behind Kimi K3 (85.0%), GLM-5.3 (83.9%), and Qwen3.8 (82.0%) in Meta's own table, but ahead of all three on MCP-Atlas tool use; available on Hugging Face, Amazon SageMaker AI, Google Cloud, and Microsoft Foundry, and runs on two Mac Studios with MLX; Muse Model License, which requires a "Built with Muse Spark Open" label </code></p>

<p><code> <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/?utm_source=ai-coding-landscape" target="_blank">Gemini 4 Argon</a> - Google DeepMind, announced September 30, 2026 for trusted cyber defenders through Google's Fairwind Program, then generally available October 13; Google's new frontier model for real-world coding, enterprise knowledge work, and cyber defense; raises the single-response output limit from 64K to 1M tokens; new state of the art on DeepSWE v1.1 at 77.9%, ahead of Claude Opus 5.5 (74.2%) and GPT-6 Astra (74.1%), though it trails both on Terminal-Bench 4.0 at 57.4%; ties for first on CWE-bench v1 at 68% and ranks #1 on the Vals Index; available through the Gemini API in Google AI Studio, in Google Antigravity for Google AI Ultra subscribers, and in the Gemini app for Ultra and Pro subscribers; introductory pricing of $2/$10 per million input/output tokens, rising to $4/$20 when the introductory period ends </code></p>

<p><code> <a href="https://research.meta.ai/blog/muse-wonder?utm_source=ai-coding-landscape" target="_blank">Muse Wonder</a> - Meta Superintelligence Labs, October 12, 2026; Meta's new frontier model family for personal and professional agents, memory, and coding, previously code-named Watermelon and trained on Meta's gigawatt-scale Prometheus data center; trained to try other approaches on long-running tasks instead of stalling; Meta reports the larger Muse Wonder Full at 79% on DeepSWE v1.1, ahead of Gemini 4 Argon at 77.9%, in its own testing; 1M-token context; $4/$20 per million input/output tokens with cached input at $0.20; available through Muse Code and the Meta Model API, with Muse Wonder Full limited to Muse Code subscribers </code></p>

<p><code> <a href="https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Thinking?utm_source=ai-coding-landscape" target="_blank">Mellum2.1</a> - JetBrains, October 8, 2026; open-weight 12B MoE coding model with 2.5B active parameters, built for coding agents; same architecture as Mellum2, with new post-training done mostly through reinforcement learning in sandboxed coding environments; JetBrains reports 47% on SWE-bench Verified, up from 2% for Mellum2, and 82 on LiveCodeBench v6; nearly twice the throughput of Qwen3.5-9B on one H200; Apache 2.0 </code></p>

<p><code> <a href="https://www.anthropic.com/claude-haiku-5-5?utm_source=ai-coding-landscape" target="_blank">Claude Haiku 5.5</a> - Anthropic, October 7, 2026; third model in the Claude 5.5 family and Anthropic's cheapest and fastest, built for high-volume work and for coding subagents that run alongside Opus 5.5 and Sonnet 5.5; the first Haiku with an adjustable effort setting; 39.2% on Terminal-Bench 4.0, up from 0.0% for Haiku 4.5 and ahead of GPT-6 Luna at 16.4%, and 46.4% on FrontierCode 1.1; $0.10/$0.50 per million input/output tokens for prompts up to 100K tokens, about 75% cheaper to run than Haiku 4.5; available on all Claude platforms, including AWS, Google Cloud, and Microsoft Azure </code></p>

<p><code> <a href="https://mistral.ai/news/mistral-large-4/?utm_source=ai-coding-landscape" target="_blank">Mistral Large 4</a> - Mistral AI, October 6, 2026 (API preview); open-weight, natively multimodal MoE with 1.05T total / 52B active parameters and a 1.6B vision encoder, trained from scratch on 3,800 NVIDIA Grace Blackwell GPUs in Mistral's own European datacenters; 49.8% on the Artificial Analysis Coding Agent Index, ahead of DeepSeek V4 Pro (0813) and Qwen3.8-Max; ranks in the top five on the Artificial Analysis Cyber Index; $0.68/$2.09 per million input/output tokens at launch; weights posted to Hugging Face on October 29 under the Mistral Ecosystem Open-Weight License, with official FP8 and NVFP4 builds </code></p>

<p><code> <a href="https://reflection.ai/blog/introducing-beam?utm_source=ai-coding-landscape" target="_blank">Beam</a> - Reflection AI, October 5, 2026; the lab's first open-weight model, a sparse MoE with 501B total / 23B active parameters built for coding, reasoning, and agentic work; pretrained on 23.8 trillion tokens, then trained with reinforcement learning on 10,500 NVIDIA GB300 GPUs for four weeks across more than 100 million rollouts; Reflection says it matches GLM-5.2 on reasoning with 3–4x less inference compute and approaches Qwen3.8-Max on coding and agentic tasks; weights released October 16 under Apache 2.0 in BF16, FP8, and NVFP4, with a safety technical report </code></p>



<br /><br />
<h3><code>September 2026</code></h3>

<p><code> <a href="https://openai.com/index/introducing-gpt-6-1-sol/?utm_source=ai-coding-landscape" target="_blank">GPT-6.1 Sol</a> - OpenAI, September 29, 2026, announced at DevDay; an upgrade to GPT-6 Sol that nearly matches GPT-6 Astra on agentic coding, computer use, and professional work at one-fifth of Astra's price; 75.2% on DeepSWE v1.1 at high effort for $0.65 per task, against Astra's best of 74.1% at $4.43; 54.0% on Terminal-Bench 4.0 at xhigh effort; 1.05M-token context and 128K max output; cuts responses with factual errors from 11.4% to 7.7%; the new default model in Codex and rolling out across GitHub Copilot; $2/$10 per million input/output tokens, with cached input at $0.10 </code></p>

<p><code> <a href="https://www.anthropic.com/claude-sonnet-5-5?utm_source=ai-coding-landscape" target="_blank">Claude Sonnet 5.5</a> - Anthropic, September 28, 2026; second model in the Claude 5.5 family, built for well-scoped everyday coding, bug fixing, and polished documents, slides, and spreadsheets; 70.6% on Terminal-Bench 4.0, up from 10.3% for Sonnet 5, and 55.5% on CursorBench 4.0; generates output more than 30% faster than Sonnet 5, making it the fastest Sonnet yet, and costs up to 30% less per task; 1M-token context and 128K max output; $2/$10 per million input/output tokens, the same as Sonnet 5; available on all Claude platforms, including AWS, Google Cloud, and Microsoft Azure </code></p>

<p><code> <a href="https://www.anthropic.com/claude-opus-5-5?utm_source=ai-coding-landscape" target="_blank">Claude Opus 5.5</a> - Anthropic, September 22, 2026; first model in the Claude 5.5 family, leading Anthropic's benchmarks in agentic coding, computer use, and knowledge work; beats Claude Fable 5.1 on every row of the launch table at 40% of Fable 5.1's price; 66.4% on Terminal-Bench 4.0, ahead of GPT-6 Astra at 57.9%; 1M-token context and 128K max output; $4/$20 per million input/output tokens, 20% below Opus 5, with cache reads at $0.20 and a faster mode at $8/$40; first Anthropic release tested before launch by outside evaluators, including METR </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-6-sol-and-luna/?utm_source=ai-coding-landscape" target="_blank">GPT-6 Sol</a> - OpenAI, September 22, 2026; balanced GPT-6 model for interactive and agentic coding, trained with the same methods as GPT-6 Astra; available in the API, Codex, ChatGPT, and GitHub Copilot; $2/$10 per million input/output tokens, half the GPT-5.6 Sol rate </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-6-sol-and-luna/?utm_source=ai-coding-landscape" target="_blank">GPT-6 Luna</a> - OpenAI, September 22, 2026; lightweight, low-cost GPT-6 model for smaller and faster coding tasks; available to free users in the ChatGPT desktop app and in Codex and GitHub Copilot; $0.10/$0.50 per million input/output tokens, the cheapest model in the GPT-6 family </code></p>

<p><code> <a href="https://x.ai/news/grok-4-7?utm_source=ai-coding-landscape" target="_blank">Grok 4.7</a> - xAI, September 21, 2026; xAI's most capable model for coding and knowledge work, built on a new 2.1-trillion-parameter base model, up 40% from Grok 4.6, with a longer reinforcement learning run weighted toward multi-hour tasks; 46.3% on CursorBench 4.0 and 71.0% on DeepSWE v1.1 at high effort; available in Cursor, Grok Build, GitHub Copilot, and the xAI API; $2/$6 per million input/output tokens, unchanged from Grok 4.6 </code></p>

<p><code> <a href="https://sakana.ai/fugu-max-release/?utm_source=ai-coding-landscape" target="_blank">Fugu Max</a> - Sakana AI, September 11, 2026; released with Fugu Ultra v2; an orchestration engine, not a single model, that coordinates a swappable pool of open and specialized models; tops six benchmarks, including Terminal-Bench 2.1 and SWEFish; $2/$6 per million input/output tokens, 40–60% below the output price of comparable frontier models </code></p>

<p><code> <a href="https://www.deepseek.com/en/news/deepseek-v4-1-flash/?utm_source=ai-coding-landscape" target="_blank">DeepSeek V4.1 Flash</a> - DeepSeek, September 10, 2026; open-weight multimodal MoE model with 552B parameters, activating 8B on input and 16B on output; DeepSeek says it beats the much larger V4 Pro on performance, cost, speed, and total runtime; 1M-token context and 384K max output; native image and text input </code></p>

<p><code> <a href="https://openai.com/index/gpt-6-astra/?utm_source=ai-coding-landscape" target="_blank">GPT-6 Astra</a> - OpenAI, September 3, 2026; flagship for the hardest end-to-end coding, computer use, and research work; a single dense reasoning model with five effort settings, a 1.05M-token context window, and 128K max output; saturates FrontierMath Tier 4 at 97.6% and ARC-AGI-3 at 99.9%, and hits 100% on ExploitBench; $10/$50 per million input/output tokens, 2.5x the GPT-5.6 Sol rate, with prompts over 272,000 tokens billed at double input; rollout began with enterprise customers in OpenAI's Daybreak cybersecurity program </code></p>

<p><code> <a href="https://9to5google.com/2026/09/02/gemini-3-8-flash-launch/?utm_source=ai-coding-landscape" target="_blank">Gemini 3.8 Flash</a> - Google DeepMind, September 2, 2026; fourth Flash release in under four months, tuned for long-horizon coding and autonomous agents; 89.4% on Terminal-Bench 2.1, 73.7% on DeepSWE v1.1, and 59.0% on OSWorld 2.0, beating Claude Opus 5 on three of Google's published benchmarks; 1M-token context, 64K output, with text, image, audio, video, and PDF input; $0.75/$3.75 per million tokens, unchanged from 3.7 Flash, with both figures set to double on January 1, 2027 </code></p>

<p><code> <a href="https://research.meta.ai/blog/introducing-muse-spark-1-3?utm_source=ai-coding-landscape" target="_blank">Muse Spark 1.3</a> - Meta Superintelligence Labs, September 2, 2026; frontier proprietary reasoning model with significant coding and agentic gains, built to sustain long-horizon work across multiple workflows in a single thread; 1M-token context with text, image, and video input; ranks #6 of 636 models on the Artificial Analysis Intelligence Index; $1.25/$4.25 per million tokens through Muse Code and the Meta Model API, with a contributor endpoint 10 to 20 times cheaper for developers who let Meta train on their data </code></p>

<p><code> <a href="https://www.anthropic.com/claude-fable-and-mythos-5-1?utm_source=ai-coding-landscape" target="_blank">Claude Fable 5.1</a> - Anthropic, September 1, 2026; 55.8% on Terminal-Bench 4.0, 73.4% on CursorBench 3.2.0, and 52.6% on Terminal-Bench-Science 0.1, more than double Fable 5; 1M-token context and 128K max output; cache reads cut 75% to $0.25 per million, lowering typical workload costs about 25% and highly agentic workloads up to 45%; $10/$50 per million input/output tokens; now cleared to identify software vulnerabilities, with roughly 60% fewer cyber safeguard interventions per Claude Code session </code></p>

<p><code> <a href="https://www.anthropic.com/claude-fable-and-mythos-5-1?utm_source=ai-coding-landscape" target="_blank">Claude Mythos 5.1</a> - Anthropic, September 1, 2026; the same model as Fable 5.1 with more permissive safeguards for vetted cyberdefenders and life scientists; 60.9% on Terminal-Bench 4.0; available through the Cyber Verification Program and the Life Sciences Verification Program, and now powers Claude Security </code></p>



<br /><br />
<h3><code>August 2026</code></h3>

<p><code> <a href="https://qwen.ai/blog?id=qwen3.8-flash-next&utm_source=ai-coding-landscape" target="_blank">Qwen3.8-Flash-Next</a> - Alibaba Cloud, August 26, 2026; open-weight multimodal MoE model with 125B parameters and 6B active per token, and an early preview of the architecture behind the coming Qwen4 family; mixes linear-attention and sparse full-attention layers; 262K-token native context, extendable to 1M; 62.5% on SWE-bench Pro, ahead of Claude Opus 4.6 Max at 53.4% and the best open-weight score on that benchmark; released under the Qwen Community License 1.0 </code></p>

<p><code> <a href="https://docs.z.ai/guides/vlm/glm-5.3-flash?utm_source=ai-coding-landscape" target="_blank">GLM-5.3-Flash</a> - Z.ai (Zhipu AI), August 26, 2026; the stealth "OX Alpha" model that topped coding leaderboards anonymously, revealed and open-sourced; 320B total / 18B active natively multimodal hybrid-attention MoE, the first multimodal model in the GLM-5 family, with a 1,048,576-token context window and image and video input; beats GLM-5.2 across benchmarks at roughly one-tenth the price, landing within half a point of Claude Opus 4.8 on Z.ai's internal coding benchmark; $0.075/$0.25 per million tokens; MIT license, weights on Hugging Face </code></p>

<p><code> <a href="https://huggingface.co/zai-org/GLM-5.3?utm_source=ai-coding-landscape" target="_blank">GLM-5.3</a> - Z.ai (Zhipu AI), API-only flagship released August 14, 2026, with weights following August 28; focused on software engineering, autonomous agents, and cybersecurity; same MoE architecture as GLM-5.2 at roughly 750B total parameters, with Z.ai attributing the gains to post-training on real-world expert workflows rather than a larger model; 1M-token context and 128K output; 50% coding improvement over GLM-5.2 on its internal Code Bench, 66.9 on DeepSWE v1.1 (up from 46.2), and 84.5% on CyberGym, narrowly ahead of Claude Mythos 5; API access through the GLM Coding Plan starting at $18/month; breaking with GLM-5.2's MIT license, ships under a bespoke "glm-5.3" license requiring any Model-as-a-Service business clearing $10B in trailing 12-month revenue to pass a Z.ai security review </code></p>

<p><code> <a href="https://qwen.ai/blog?id=qwen3.8-27b&utm_source=ai-coding-landscape" target="_blank">Qwen3.8-27B</a> - Alibaba Cloud, August 14, 2026; dense 27B open-weights model accepting text, image, and video, the smaller companion to Qwen3.8-Max; native 262,144-token context extensible to 1M; outperforms Claude Opus 4.6 Max on 16 of the 24 benchmarks in its official model card, with the largest wins in agentic coding (61.7 vs 53.4 on SWE-bench Pro), instruction following (79.5 vs 62.5 on IFBench), and computer use (84.3 vs 72.7 on OSWorld-Verified); 90.3% on LiveCodeBench v6; Apache 2.0 license </code></p>

<p><code> <a href="https://api-docs.deepseek.com/updates/?utm_source=ai-coding-landscape" target="_blank">DeepSeek V4 Pro (0813)</a> - DeepSeek, August 13, 2026; V4 Pro leaves preview for general availability across the app, web, and API; adds three reasoning-effort levels and native OpenAI Responses API compatibility, with endpoint identifiers unchanged; 1M-token context with output up to 384,000 tokens; tiered pricing took effect August 16, with off-peak usage at half the peak rate </code></p>

<p><code> <a href="https://x.ai/news/grok-4-6?utm_source=ai-coding-landscape" target="_blank">Grok 4.6</a> - xAI, August 12, 2026; built for long-running agents, agentic coding, and interactive visual work, with a 500K-token context window and a new xhigh effort tier; big jumps over Grok 4.5 on DeepSWE (54 to 65.9) and APEX-Agents (47.1 to 57.5), scoring 61 on the Artificial Analysis Intelligence Index to match GPT-5.6 Sol; LiveBench agentic coding regressed, 56.5 to 54.2, the one measured step backward; $2/$6 per million tokens with cached input at $0.50, rising to $4/$12 for prompts of 200K or more </code></p>

<p><code> <a href="https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2?utm_source=ai-coding-landscape" target="_blank">Muse Spark 1.2</a> - Meta Superintelligence Labs, August 5, 2026; a coding-focused release shipped alongside Muse Code, Meta's terminal coding agent, co-trained with the model it runs on; 82.9% on Terminal-Bench 2.1 and 59.3% on DeepSWE 1.1, second only to Claude Opus 5 on Meta's own comparison table, though 1.2 was benchmarked inside Muse Code while 1.1 was benchmarked on mini-swe-agent, so the gain reflects model plus harness; Meta said on August 10 that open weights are coming, without a date </code></p>

<p><code> <a href="https://qwen.ai/blog?id=qwen3.8&utm_source=ai-coding-landscape" target="_blank">Qwen3.8-Max</a> - Alibaba Cloud, August 3, 2026, following the July 19 WAIC preview; 2.4T-parameter multimodal flagship for autonomous long-horizon coding and knowledge work, with vision as a continuous feedback loop for planning, execution, and self-correction rather than static input; Alibaba highlights 10+ day runs from an empty repository to production, 500+ turns of chip-design optimization, and 365 days of simulated e-commerce strategy; $2.00/$6.00 per million tokens with implicit caching at $0.25; open weights followed August 12 as Qwen3.8-2.4T-A95B, the first downloadable Max-class Qwen, 2.4T total with 95B active, though the checkpoint is text-only with thinking forced on and ships under a custom license rather than the Apache 2.0 used for the 27B sibling </code></p>



<br /><br />
<h3><code>July 2026</code></h3>

<p><code> <a href="https://www.anthropic.com/news/claude-opus-5?utm_source=ai-coding-landscape" target="_blank">Claude Opus 5</a> - Anthropic, July 24, 2026; new default on Claude Max and strongest model on Claude Pro, approaching Fable 5's frontier intelligence at half the price; new state of the art on Frontier-Bench and GDPval-AA, more than doubling Opus 4.8's Frontier-Bench score; on CursorBench 3.2 at max effort, comes within 0.5% of Fable 5's peak at half the cost; three times the next-best model on ARC-AGI 3; remains behind Mythos 5 on biology research and exploit development, though close on vulnerability identification; Anthropic's automated behavioral audit found it the most aligned model to date; $5/$25 per million tokens, with Fast mode at 2.5x speed for double the price </code></p>

<p><code> <a href="https://www.kimi.com/blog/kimi-k3?utm_source=ai-coding-landscape" target="_blank">Kimi K3</a> - Moonshot AI, July 16, 2026; the world's first open 3T-class model, 2.8T total parameters on a new Kimi Delta Attention and Attention Residuals architecture, with native vision and a 1M-token context window; Stable LatentMoE activates 16 of 896 experts for roughly 2.5x better scaling efficiency than Kimi K2; Moonshot says it trails Claude Fable 5 and GPT-5.6 Sol overall but leads on several benchmarks, including 88.3% on Terminal-Bench 2.1, 81.2% on FrontierSWE, and 91.2% on BrowseComp; $0.30/$3.00/$15.00 per million tokens for cache-hit input, cache-miss input, and output; weights released July 26 on Hugging Face at ~594GB in native MXFP4, under a custom "kimi-k3" license requiring Model-as-a-Service businesses over $20M in trailing 12-month revenue to sign a separate commercial agreement; Moonshot calls it "open weight," not "open source" </code></p>

<p><code> <a href="https://thinkingmachines.ai/news/introducing-inkling/?utm_source=ai-coding-landscape" target="_blank">Inkling</a> - Thinking Machines Lab, July 15, 2026; the lab's first release, an open-weights MoE transformer with 975B total / 41B active parameters, up to 1M-token context, pretrained on 45 trillion tokens across text, images, audio, and video; supports controllable thinking effort and native multimodal reasoning rather than optimizing for a single benchmark; 77.6% on SWE-Bench Verified, 54.3% on SWE-Bench Pro Public, and 63.8% on Terminal-Bench 2.1, reaching Nemotron 3 Ultra's Terminal-Bench score at roughly one-third the tokens; shipped with a preview of Inkling-Small, a 276B/12B-active sibling that matches or exceeds it on several benchmarks; full weights including an NVFP4 checkpoint on Hugging Face, fine-tunable on the lab's Tinker platform, with API access via Together, Fireworks, Modal, Databricks, and Baseten </code></p>

<p><code> <a href="https://openai.com/index/gpt-5-6/?utm_source=ai-coding-landscape" target="_blank">GPT-5.6 (Sol, Terra, Luna)</a> - OpenAI, July 9, 2026; three-tier family where the number marks the generation and each name marks a durable capability tier that can advance on its own schedule; Sol is the flagship for complex coding, cybersecurity, and long-running agentic work at $5/$30 per million tokens; Terra is the balanced everyday tier, competitive with GPT-5.5 at about half the cost, at $2.50/$15; Luna is the fastest and cheapest at $1/$6; Sol with max reasoning sets a new state of the art on the Artificial Analysis Coding Agent Index at 80, plus new highs on Terminal-Bench 2.1 and DeepSWE; introduces max reasoning effort and an ultra mode that runs subagents concurrently; all three tiers are classified at OpenAI's "High" risk level for cyber and biological/chemical capability </code></p>

<p><code> <a href="https://ai.meta.com/blog/introducing-muse-spark-meta-model-api/?utm_source=ai-coding-landscape" target="_blank">Muse Spark 1.1</a> - Meta Superintelligence Labs, July 9, 2026; multimodal reasoning model for agentic tool use, computer use, and coding, with a 1M-token context window and support for orchestrating multi-agent systems as either primary agent or subagent; handles large codebases including bug diagnosis, feature implementation, and large-scale migrations; 61.5% on SWE-Bench Pro, 80.0% on Terminal-Bench 2.1, and 53.3% on DeepSWE 1.1; leads its benchmark comparison on several agentic evals, including 88.1% on MCP Atlas, 54.7% on JobBench, and 62.1% on Humanity's Last Exam with tools, ahead of Gemini 3.1 Pro, Claude Opus 4.8, and GPT-5.5; launched with the public preview of the Meta Model API, Meta's first paid developer offering, at $1.25/$4.25 per million tokens; early partners include Replit, Cline, and Box </code></p>

<p><code> <a href="https://cursor.com/blog/grok-4-5?utm_source=ai-coding-landscape" target="_blank">Grok 4.5</a> - Cursor and SpaceXSI, July 8, 2026; MoE model trained jointly by the two companies, Cursor's first built for more than software engineering, spanning data science, finance, legal work, and other knowledge domains; trained on trillions of tokens of Cursor usage data plus reinforcement learning on difficult problems built by a distributed agent system; new cybersecurity safeguards detect and block bad actors outright rather than silently downgrading intelligence; available in Cursor across desktop, web, iOS, CLI, and SDK; $2/$6 per million tokens for the base model, $4/$18 for the fast variant; a distinct model class from Composer 2.5, which Cursor continues to offer separately </code></p>

<p><code> <a href="https://cognition.com/blog/swe-1-7?utm_source=ai-coding-landscape" target="_blank">SWE-1.7</a> - Cognition, July 8, 2026; proprietary software-engineering model trained on a Kimi K2.7 base with a refined reinforcement-learning recipe, optimized for long-horizon asynchronous coding; 42.3% on Cognition's own FrontierCode benchmark and about 81.5% on Terminal-Bench 2.1, which the company positions as within a few points of Claude Opus 4.8 and GPT-5.5; runs at 1,000 tokens per second via Cerebras at $1.97 per task; available inside Devin on Web, Desktop, and CLI; not open source, and the benchmark and cost claims come from Cognition's own launch materials rather than independent testing </code></p>

<p><code> <a href="https://www.tencent.com/en-us/articles/2202386.html?utm_source=ai-coding-landscape" target="_blank">Hy3</a> - Tencent, July 6, 2026, following the April 23 preview; 295B total / 21B active MoE with an additional 3.8B-parameter MTP layer, built on a hybrid fast-and-slow-thinking architecture; 57.9% on SWE-bench Pro, 68.3% on SWE-bench Multilingual, 45.6% on NL2repo, and 71.7% on Terminal Bench 2.1, which Tencent says is competitive with GLM-5.1 and GLM-5.2; positioned as a cost-efficient model for software development, office work, financial modeling, front-end design, and game production, with two to five times better parameter efficiency than flagship models; 256K context; Apache 2.0, available day one on Hugging Face and ModelScope, with progressive rollout to OpenRouter, Cline, and Kilo; API live on Tencent Cloud TokenHub </code></p>

<p><code> <a href="https://www.anthropic.com/news/claude-fable-5-mythos-5?utm_source=ai-coding-landscape" target="_blank">Claude Fable 5</a> - Anthropic, originally launched June 9, 2026, then suspended under export controls and redeployed July 1; a Mythos-class model made safe for general use via safety classifiers that fall back to Opus 4.8 on cybersecurity, biology/chemistry, and distillation queries; state of the art on software engineering, vision, knowledge work, and long-horizon agentic tasks; scored highest among frontier models on Cognition's FrontierCode evaluation; $10/$50 per million tokens </code></p>

<p><code> <a href="https://www.anthropic.com/news/claude-fable-5-mythos-5?utm_source=ai-coding-landscape" target="_blank">Claude Mythos 5</a> - Anthropic, originally launched June 9, 2026, then suspended under export controls and redeployed July 1; the same underlying model as Fable 5 with all safeguards lifted; not generally available, restricted to vetted Project Glasswing cyberdefense and critical infrastructure partners, with a separate trusted access program for biomedical researchers planned; $10/$50 per million tokens </code></p>



<br /><br />
<h3><code>June 2026</code></h3>

<p><code> <a href="https://www.anthropic.com/news/claude-sonnet-5?utm_source=ai-coding-landscape" target="_blank">Claude Sonnet 5</a> - Anthropic, June 30, 2026; most agentic Sonnet yet, with performance close to Opus 4.8 at a lower price; default model for Free and Pro plans, also available in Claude Code and the Claude Platform; cyber safeguards enabled by default but substantially weaker cyber capabilities than Opus 4.8 and Mythos 5; introductory pricing $2/$10 per million tokens through August 31, 2026, then $3/$15 </code></p>

<p><code> <a href="https://longcat.chat/blog/longcat-2.0?utm_source=ai-coding-landscape" target="_blank">LongCat-2.0</a> - Meituan, June 30, 2026; 1.6T-parameter MoE coding and agentic model with ~48B activated parameters per token, a 1M-token context window via LongCat Sparse Attention, and 35T+ pretraining tokens; trained entirely on a 50,000-card domestic AI ASIC cluster with no Nvidia hardware, a first at this scale for non-Nvidia training; previously ran anonymously on OpenRouter as "Owl Alpha," where it led developer usage charts for two months; 59.5 SWE-Bench Pro, 70.8 Terminal-Bench 2.1, 77.3 SWE-Bench Multilingual; MIT licensed; API priced at $0.75/$2.95 per million tokens with no charge for cache hits</code></p>

<p><code> <a href="https://huggingface.co/Qwen/Qwen-AgentWorld-35B-A3B?utm_source=ai-coding-landscape" target="_blank">Qwen-AgentWorld</a> - Qwen (Alibaba), June 23, 2026; not a coding model but a world model for simulating coding and agent environments; predicts the next environment state given an agent's action and history across seven domains including Terminal, SWE, Web, and OS; built on Qwen3.5-35B-A3B-Base, 35B total / 3B active, 262K context, Apache 2.0; a larger 397B-A17B variant tops its own AgentWorldBench; useful for training and evaluating coding agents rather than writing code directly </code></p>

<p><code> <a href="https://sakana.ai/fugu/?utm_source=ai-coding-landscape" target="_blank">Sakana Fugu</a> - Sakana AI, June 22, 2026; not a standalone model but a multi-agent orchestration system delivered as one OpenAI-compatible API, shipping in two tiers (Fugu and Fugu Ultra); dynamically assembles and coordinates a pool of existing frontier models per task, drawing on two ICLR 2026 papers (TRINITY and Conductor) on learned model orchestration; reports SWE-Bench Pro 73.7 and TerminalBench 2.1 82.1 for Fugu Ultra, though benchmarks compare the orchestrated ensemble against single frontier models and the underlying model pool is proprietary and undisclosed; positioned explicitly as frontier capability without export-control exposure; Fugu Ultra priced at $5/$30 per million tokens; not available in the EU/EEA </code></p>

<p><code> <a href="https://huggingface.co/zai-org/GLM-5.2?utm_source=ai-coding-landscape" target="_blank">GLM-5.2</a> - Z.ai (Zhipu), launched June 13, 2026 with MIT open weights released June 16; flagship long-horizon and coding model in the GLM-5 family; 744B-parameter MoE with ~40B active per token and a solid 1M-token context window; introduces IndexShare, which reuses one indexer across every four sparse attention layers to cut per-token FLOPs by 2.9x at 1M context, plus an improved MTP layer that lifts speculative-decoding acceptance length by up to 20%; multiple thinking-effort levels (High and Max); 62.1 SWE-bench Pro, 81.0 Terminal-Bench 2.1, 63.7 ProgramBench; no regional limits </code></p>

<p><code> <a href="https://huggingface.co/moonshotai/Kimi-K2.7-Code?utm_source=ai-coding-landscape" target="_blank">Kimi K2.7 Code</a> - Moonshot AI, June 12, 2026; coding-focused agentic model built on Kimi K2.6; 1T total / 32B active MoE with 256K context, native INT4 quantization, and multimodal input (image and video) via a 400M-parameter MoonViT vision encoder; improves long-horizon coding task completion while cutting thinking-token usage roughly 30% versus K2.6; open weights under Modified MIT License </code></p>


<p><code> <a href="https://huggingface.co/CohereLabs/North-Mini-Code-1.0?utm_source=ai-coding-landscape" target="_blank">North Mini Code 1.0</a> - Cohere Labs, June 9, 2026; 30B total / 3B active open-weight MoE model optimized for code generation, agentic software engineering, and terminal tasks; 256K context window with 64K max output; decoder-only sparse MoE using interleaved sliding-window and global attention; post-trained with cascaded SFT followed by reinforcement learning with verifiable rewards (RLVR); released under Apache 2.0 </code></p>

<p><code> <a href="https://research.nvidia.com/labs/nemotron/Nemotron-3-Ultra/?utm_source=ai-coding-landscape" target="_blank">Nemotron 3 Ultra</a> - NVIDIA, June 4, 2026; 550B total parameters, 55B active; open-weight hybrid Mamba-Transformer MoE built for long-running agentic coding and orchestration workflows; scores 48 on the Artificial Analysis Intelligence Index, making it the highest-scoring open-weight model from a US lab at release; 65–70.4% on SWE-bench Verified; up to 5x higher inference throughput than comparable open models; weights, training recipes, and quantized variants all released publicly </code></p>

<p><code> <a href="https://www.minimaxi.com?utm_source=ai-coding-landscape" target="_blank">MiniMax M3</a> - MiniMax, June 1, 2026; first open-weight model to combine frontier-level coding, a 1M-token context window, and native multimodal input (text, image, video) in a single architecture; uses new MiniMax Sparse Attention (MSA) design; 59.0% SWE-Bench Pro; API live at launch, open weights committed to Hugging Face and GitHub within ten days </code></p>



<br /><br />
<h3><code>May 2026</code></h3>
<p><code> <a href="https://www.anthropic.com/news/claude-opus-4-8?utm_source=ai-coding-landscape" target="_blank">Claude Opus 4.8</a> - Anthropic, May 28, 2026; improvements across coding, agentic tasks, and long-horizon professional work; 88.6% SWE-bench Verified, 69.2% SWE-bench Pro; introduces dynamic workflows in Claude Code enabling hundreds of parallel subagents in a single session; pricing held flat from Opus 4.7 at $5/$25 per million tokens </code></p>
<p><code> <a href="https://qwen.ai?utm_source=ai-coding-landscape" target="_blank">Qwen3 Coder Next</a> - Alibaba Cloud, listed May 18, 2026 on LLM Gateway; open-weight 80B MoE with 3B active parameters designed for coding agents and local deployment; originally released February 4, 2026 </code></p>
<p><code> <a href="https://qwen.ai?utm_source=ai-coding-landscape" target="_blank">Qwen 3.7 Max</a> - Alibaba Cloud, announced May 20, 2026 at the Alibaba Cloud Summit; API-only flagship with 1M-token context, native extended-thinking mode, and benchmark wins on SWE-Pro (60.6) and Terminal-Bench 2.0 (69.7); no open weights at launch </code></p>
<p><code> <a href="https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-studio-io-2026/?utm_source=ai-coding-landscape" target="_blank">Gemini 3.5 Flash</a> - Google DeepMind, announced at Google I/O 2026 (May 19); Google's strongest agentic and coding model at launch, scoring 76.2% on Terminal-Bench 2.1; available at roughly half the cost of comparable frontier models; co-developed with Antigravity and powers Antigravity 2.0 </code></p>
<p><code> <a href="https://cursor.com/blog/composer?utm_source=ai-coding-landscape" target="_blank">Cursor Composer 2.5</a> - Cursor, May 18, 2026; agentic coding model fine-tuned on Moonshot AI's open-weight Kimi K2.5 checkpoint; 79.8% SWE-Bench Multilingual, 69.3% Terminal-Bench 2.0; priced at $0.50 per million input tokens, roughly one-tenth the cost of Claude Opus 4.7 at launch </code></p>
<p><code> <a href="https://deepmind.google/models/gemini/flash-lite/?utm_source=ai-coding-landscape" target="_blank">Gemini 3.1 Flash Lite</a> - Google DeepMind, hit AI gateways May 8, 2026; default-tier successor </code></p>
<p><code> <a href="https://www.zyphra.com?utm_source=ai-coding-landscape" target="_blank">Zyphra ZAYA1-8B</a> - Zyphra, May 6, 2026; 8B MoE with ~760M active parameters trained entirely on AMD Instinct MI300X hardware; released under Apache 2.0; targets coding, mathematics, and reasoning at unusually high intelligence density per active parameter </code></p>
<p><code> <a href="https://openai.com?utm_source=ai-coding-landscape" target="_blank">GPT-5.5 Instant</a> - OpenAI, became ChatGPT default May 5, 2026; replaced GPT-5.4 Instant as the default-tier model hundreds of millions of users interact with daily </code></p>


<br /><br />
<h3><code>April 2026</code></h3>

<p><code> <a href="https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro?utm_source=ai-coding-landscape" target="_blank">DeepSeek V4 Pro</a> - DeepSeek, released April 24; 1.6T total / 49B active parameters, new architecture and largest DeepSeek model to date; hybrid thinking/non-thinking; 1M token context window; #2 open-weight reasoning model on Artificial Analysis Intelligence Index; leads open-weight models on GDPval-AA agentic work tasks; MIT license </code></p>

<p><code> <a href="https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash?utm_source=ai-coding-landscape" target="_blank">DeepSeek V4 Flash</a> - DeepSeek, released April 24; 284B total / 13B active parameters; DeepSeek's first two-tier lineup with Flash positioned for fast, low-cost inference; one of the cheapest small frontier models available; MIT license </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-5-5/?utm_source=ai-coding-landscape" target="_blank">GPT-5.5</a> - OpenAI, released April 23; smartest and most intuitive model yet, excels at agentic coding, computer use, and knowledge work; more token-efficient than GPT-5.4 for most Codex tasks while matching per-token latency; 82.7% on Terminal-Bench 2.0; available to Plus, Pro, Business, and Enterprise users in ChatGPT and Codex; GPT-5.5 Pro variant available for Pro/Business/Enterprise </code></p>

<p><code> <a href="https://forum.moonshot.ai/t/meet-kimi-k2-6-advancing-open-source-coding/369?utm_source=ai-coding-landscape" target="_blank">Kimi K2.6</a> - Moonshot AI, released April 20; open-weight 1T-parameter MoE with 32B active parameters; first open-weight model to beat GPT-5.4 (xhigh) on SWE-Bench Pro; 80.2% on SWE-Bench Verified, 58.6% on SWE-Bench Pro; supports 4,000+ tool calls and 12+ hour continuous execution; strong cross-language generalization across Rust, Go, Python, and front-end; 256K context window </code></p>

<p><code> <a href="https://www.anthropic.com/news/claude-opus-4-7?utm_source=ai-coding-landscape" target="_blank">Claude Opus 4.7</a> - Anthropic, most capable generally available model; scores 87.6% on SWE-bench Verified and 64.3% on SWE-bench Pro; excels at long-horizon agentic tasks, complex multi-step coding, and professional knowledge work; adds high-resolution vision (2,576px) for improved accuracy on charts, documents, and UIs; new adaptive thinking and configurable effort levels including xhigh mode for demanding coding tasks; 1M token context window; first Opus model with automated cybersecurity safeguards and a Cyber Verification Program for security professionals </code></p>

<p><code> <a href="https://www.minimaxi.com/en/news?utm_source=ai-coding-landscape" target="_blank">MiniMax M2.7</a> - MiniMax, released April 13; self-evolving capabilities via production feedback loops; 56.22% on SWE-Bench Pro; most cost-efficient option in its performance tier at ~$0.30/M input tokens; 200K context window </code></p>

<p><code> <a href="https://research.meta.ai/blog/introducing-muse-spark-msl?utm_source=ai-coding-landscape" target="_blank">Meta Muse Spark</a> - Meta, released April 8 from Meta Superintelligence Labs; Meta's first proprietary (non-open-source) model; scores 52 on the Artificial Analysis Intelligence Index (vs. Llama 4 Maverick's 18); leads all models on CharXiv Reasoning at 86.4%; available free on meta.ai in Instant and Thinking modes </code></p>

<p><code> <a href="https://www.zhipuai.cn/en?utm_source=ai-coding-landscape" target="_blank">GLM-5.1</a> - Z.ai (Zhipu AI), released April 7; 754B MoE; 58.4% on SWE-Bench Pro; Code Arena Elo of 1,530, third globally on agentic web development leaderboard; strong front-end component generation; MIT license </code></p>

<p><code> <a href="https://deepmind.google/models/gemma/?utm_source=ai-coding-landscape" target="_blank">Gemma 4</a> - Google DeepMind, four open-weight variants (E2B through 31B Dense) released April 2 under Apache 2.0 for the first time — removing prior commercial restrictions; 31B Dense scores 80% on LiveCodeBench v6 and 89.2% on AIME 2026; natively multimodal with function calling and agentic workflow support; runs locally from phones to workstations; Codeforces ELO jumped from 110 in Gemma 3 to 2,150 </code></p>

<br /><br />
<h3><code>March 2026</code></h3>

<p><code> <a href="https://openai.com/index/introducing-gpt-5-4/?utm_source=ai-coding-landscape" target="_blank">GPT-5.4</a> - OpenAI, most capable and efficient frontier model for professional work; first mainline model to incorporate GPT-5.3-Codex's coding capabilities into a general-purpose model; adds native computer use (75% on OSWorld, surpassing the 72.4% human expert baseline); 1M token context window; scores 83% on GDPval knowledge work benchmark and ~80% on SWE-bench Verified; rolled out March 5 across ChatGPT, the API, and Codex </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-5-4-mini-and-nano/?utm_source=ai-coding-landscape" target="_blank">GPT-5.4 mini & nano</a> - OpenAI, smaller efficient variants released March 17; mini approaches GPT-5.4-level coding performance at ~6x lower cost and is available as a subagent in Codex; nano targets classification, data extraction, and lightweight coding subagents; both optimized for fast iteration in coding workflows </code></p>

<p><code> <a href="https://blogs.nvidia.com/blog/nemotron-3-super-agentic-ai/?utm_source=ai-coding-landscape" target="_blank">NVIDIA Nemotron 3 Super</a> - NVIDIA, 120B parameter open-weight hybrid Mamba-Transformer MoE (12B active per token) released at GTC March 11; sets new open-weight record of 60.47% on SWE-bench Verified; 1M token context window; 5x higher throughput than prior generation; optimized for multi-agent systems with entire-codebase-in-context capability; fully open — weights, datasets, and training recipes released under NVIDIA Nemotron Open Model License </code></p>

<p><code> <a href="https://mistral.ai/news/mistral-small-4?utm_source=ai-coding-landscape" target="_blank">Mistral Small 4</a> - Mistral AI, 119B parameter MoE (6B active per token) released March 16; unifies four previously separate products — Magistral (reasoning), Pixtral (multimodal vision), Devstral (agentic coding), and Mistral Small (instruct) — into a single model; configurable reasoning effort per request; 256K context window; 40% faster and 3x higher throughput vs. predecessor; Apache 2.0 license </code></p>

<p><code> <a href="https://huggingface.co/zai-org/GLM-5.1?utm_source=ai-coding-landscape" target="_blank">GLM-5.1</a> - Z.ai (Zhipu AI), coding-optimized iteration of GLM-5 (744B MoE, 40B active) released March 27; achieves 94.6% of Claude Opus 4.6's coding benchmark performance; MIT license; GLM Coding Plan starts at $3/month — a significant cost-to-performance disruption for coding-heavy workloads </code></p>


<br /><br />
<h3><code>February 2026</code></h3>

<p><code> <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-pro/?utm_source=ai-coding-landscape" target="_blank">Gemini 3.1 Pro</a> - Google DeepMind, upgraded core intelligence for the Gemini 3 series with improved reasoning — scores 77.1% on ARC-AGI-2 (more than double Gemini 3 Pro) and 80.6% on SWE-bench Verified; 1M token context window with 65K output; leads most general benchmarks and ranked #1 on Artificial Analysis Intelligence Index at launch; available via Gemini API, Vertex AI, AI Studio, and Google Antigravity </code></p>

<p><code> <a href="https://www.anthropic.com/news/claude-sonnet-4-6?utm_source=ai-coding-landscape" target="_blank">Claude Sonnet 4.6</a> - Anthropic, leads GDPval-AA Elo benchmark for real expert-level work with 1,633 points; preferred over previous Sonnet 70% of the time in Claude Code testing; 1M token context window (beta); default model on Claude.ai free and pro plans and powering GitHub Copilot's coding agent </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-5-3-codex-spark/?utm_source=ai-coding-landscape" target="_blank">GPT-5.3-Codex-Spark</a> - A research preview of OpenAI's first model designed for real-time, ultra-fast coding. Powered by Cerebras Wafer Scale Engine 3, it delivers more than 1,000 tokens per second with near-instant responsiveness, optimized for interactive work like making targeted logic edits or refining interfaces. While smaller than the full GPT-5.3-Codex, it demonstrates strong agentic performance on SWE-Bench Pro and Terminal-Bench 2.0 (58.4% accuracy) in a fraction of the time. Features a 128k context window and a lightweight working style that prioritizes minimal, high-speed edits to keep developers in a tight interactive loop </code></p>

<p><code> <a href="https://qwen.ai/blog?id=qwen3.5&utm_source=ai-coding-landscape" target="_blank">Qwen3.5</a> - Alibaba Cloud, 397B parameter native vision-language model with only 17B active per forward pass via hybrid linear attention (Gated Delta Networks) and sparse MoE architecture; strong across reasoning, coding, agent capabilities, and multimodal understanding; 76.4% on SWE-bench Verified, 52.5% on Terminal-Bench 2; 1M context window; multilingual support expanded from 119 to 201 languages; 8.6x decoding throughput improvement </code></p>

<p><code> <a href="https://docs.z.ai/guides/llm/glm-5?utm_source=ai-coding-landscape" target="_blank">Zhipu AI GLM-5</a> - A flagship Mixture-of-Experts (MoE) model with 745B total parameters (44B active) designed for "Agentic Engineering." It achieves state-of-the-art performance for open-source models, narrowing the gap with Claude Opus 4.5 in complex system refactoring and deep debugging. Features a 200k token context window and is released under a permissive MIT license. Notably trained independently of US hardware, utilizing Huawei Ascend infrastructure and the MindSpore framework </code></p>

<p><code> <a href="https://platform.minimax.io/docs/guides/models-intro?utm_source=ai-coding-landscape" target="_blank">MiniMax 2.5</a> - A peak-performance model optimized specifically for end-to-end developer workflows, including multi-file edits and test-validated repairs. It leads industry leaderboards with an 80.2% score on SWE-Bench and operates 37% faster than comparable frontier models. Supports a 200k context window and a specialized "thinking mode" for complex logic. Designed for high-efficiency agent loops, it offers a significantly lower cost-to-performance ratio for long-running autonomous sessions </code></p>

<p><code> <a href="https://www.anthropic.com/news/claude-opus-4-6?utm_source=ai-coding-landscape" target="_blank">Claude Opus 4.6</a> - Anthropic's smartest model with improved coding skills including better planning, sustained agentic tasks, operation in larger codebases, and enhanced code review and debugging to catch its own mistakes. First Opus-class model with 1M token context window (beta). Applies capabilities to everyday work tasks including financial analyses, research, and document/spreadsheet/presentation creation. Achieves state-of-the-art performance on Terminal-Bench 2.0 (agentic coding), Humanity's Last Exam (multidisciplinary reasoning), GDPval-AA (knowledge work tasks), and BrowseComp (information retrieval). Maintains industry-leading safety profile with low rates of misaligned behavior </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-5-3-codex/?utm_source=ai-coding-landscape" target="_blank">GPT-5.3-Codex</a> - OpenAI's most capable agentic coding model, combining the coding performance of GPT-5.2-Codex with GPT-5.2's reasoning capabilities in a single model that's 25% faster. Handles long-running tasks involving research, tool use, and complex execution. You can steer and interact with it mid-task without losing context. First OpenAI model to help create itself </code></p>


<br /><br />
<h3><code>January 2026</code></h3>

<p><code> <a href="https://huggingface.co/allenai/SERA-32B?utm_source=ai-coding-landscape" target="_blank">SERA-32B</a> - Ai2, the first model in Ai2's <a href="https://huggingface.co/collections/allenai/open-coding-agents?utm_source=ai-coding-landscape" target="_blank">Open Coding Agents</a> series, a state-of-the-art open-source coding agent that achieves 49.5% on SWE-bench Verified, matching the performance of frontier open models like Devstral-Small-2 (24B) and larger models like GLM-4.5-Air (110B); trained using Soft Verified Generation (SVG), a simple and efficient method that is 26x cheaper than reinforcement learning and 57x cheaper than previous synthetic data methods to reach equivalent performance with a total cost for data generation and training of approximately $2,000 (40 GPU-days) </code></p>

<p><code> <a href="https://huggingface.co/moonshotai/Kimi-K2.5?utm_source=ai-coding-landscape" target="_blank">Kimi K2.5</a> - Moonshot AI, Open-Source Visual Agentic Intelligence. Global SOTA on Agentic Benchmarks: HLE full set (50.2%), BrowseComp (74.9%); Open-source SOTA on Vision and Coding: MMMU Pro (78.5%), VideoMMMU (86.6%), SWE-bench Verified (76.8%); Code with Taste: turn chats, images & videos into aesthetic websites with expressive motion; Agent Swarm (Beta): self-directed agents working in parallel, at scale. Up to 100 sub-agents, 1,500 tool calls, 4.5× faster compared with single-agent setup </code></p>

<p><code> <a href="https://huggingface.co/zai-org/GLM-4.7-Flash?utm_source=ai-coding-landscape" target="_blank">GLM-4.7-Flash</a> - Z.ai, a local coding and agentic assistant setting a new standard for the 30B class, balancing high performance with efficiency, making it the perfect lightweight deployment option; also recommended for creative writing, translation, long-context tasks, and roleplay </code></p>


<br /><br />
<h3><code>December 2025</code></h3>

<p><code> <a href="https://huggingface.co/MiniMaxAI/MiniMax-M2.1?utm_source=ai-coding-landscape" target="_blank">M2.1</a> - MiniMax, a new open-source AI model with 10 billion activated parameters (230 billion total) democratizing high-performance agentic capabilities, scoring 74.0 on SWE-bench Verified and 91.5 on VIBE-Web benchmarks. It excels in multi-language programming (Rust, Java, Go, C++, TypeScript, etc.), UI development, and complex real-world office workflows while offering full transparency and accessibility through both HuggingFace weights and API access </code></p>

<p><code> <a href="https://huggingface.co/zai-org/GLM-4.7?utm_source=ai-coding-landscape" target="_blank">GLM-4.7</a> - Z.ai, optimized for AI coding assistance, this updated model shows major improvements over GLM-4.6 across coding tasks (including 5.8% gain on SWE-bench and 12.9% on multilingual coding), UI/webpage generation, tool usage, and complex reasoning with better performance in chat, creative writing, and role-play scenarios </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-5-2-codex/?utm_source=ai-coding-landscape" target="_blank">GPT-5.2-Codex</a> - OpenAI, the most advanced agentic coding model yet for complex, real-world software engineering. An optimized version of GPT‑5.2 ⁠for agentic coding in Codex, including improvements on long-horizon work through context compaction, stronger performance on large code changes like refactors and migrations, improved performance in Windows environments, and significantly stronger cybersecurity capabilities </code></p>

<p><code> <a href="https://blog.google/products/gemini/gemini-3-flash/?utm_source=ai-coding-landscape" target="_blank">Gemini 3 Flash</a> - Google, delivers high-speed, pro-grade reasoning and outperforms even the Pro model in coding benchmarks, making it an ideal tool for low-latency agentic workflows and complex multimodal tasks like video analysis and real-time data extraction </code></p>

<p><code> <a href="https://openai.com/index/introducing-gpt-5-2/?utm_source=ai-coding-landscape" target="_blank">GPT‑5.2 Thinking</a> - OpenAI, sets a new state of the art of 55.6% on SWE-Bench Pro, a rigorous evaluation of real-world software engineering. This model can more reliably debug production code, implement feature requests, refactor large codebases, and ship fixes end-to-end with less manual intervention </code></p>

<p><code> <a href="https://mistral.ai/news/devstral-2-vibe-cli?utm_source=ai-coding-landscape" target="_blank">Devstral 2</a> - Mistral AI, our next-generation coding model family available in two sizes: Devstral 2 (123B) and Devstral Small 2 (24B). Devstral sets the open state-of-the-art for code agents. Devstral 2 ships under a modified MIT license, while Devstral Small 2 uses Apache 2.0. Both are open-source and permissively licensed to accelerate distributed intelligence </code></p>

<p><code> <a href="https://huggingface.co/EssentialAI/rnj-1-instruct?utm_source=ai-coding-landscape" target="_blank">rnj-1-instruct</a> - Essential AI, trained from scratch and optimized for code and STEM with capabilities on par with SOTA open-weight models, performs well across a range of programming languages and boasts strong agentic capabilities (e.g., inside agentic frameworks like mini-SWE-agent), while also excelling at tool-calling </code></p>



<br /><br />
<h3><code>November 2025</code></h3>

<p><code> <a href="https://www.anthropic.com/news/claude-opus-4-5?utm_source=ai-coding-landscape" target="_blank">Claude Opus 4.5</a> - Anthropic, intelligent, efficient, and the best model in the world for coding, agents, and computer use, also meaningfully better at everyday tasks like deep research and working with slides and spreadsheets </code></p>

<p><code> <a href="https://openai.com/index/gpt-5-1-codex-max/?utm_source=ai-coding-landscape" target="_blank">GPT-5.1-Codex-Max</a> - OpenAI, an update to our foundational reasoning model, which is trained on agentic tasks across software engineering, math, research, and more, faster, more intelligent, and more token-efficient </code></p>

<p><code> <a href="https://blog.google/technology/developers/gemini-3-developers/?utm_source=ai-coding-landscape" target="_blank">Gemini 3</a> - Google, our most intelligent model that can help bring any idea to life, delivers unparalleled results across every major AI benchmark compared to previous versions, also surpasses 2.5 Pro at coding, mastering both agentic workflows and complex zero-shot tasks </code></p>

<p><code> <a href="https://news.aibase.com/news/22712?utm_source=ai-coding-landscape" target="_blank">Doubao-Seed-Code</a> - ByteDance Volcengine, achieve breakthroughs in performance, price, and migration cost, and deeply integrated with the TRAE development environment </code></p>

<p><code> <a href="https://x.com/OpenAIDevs/status/1986861736041853368?s=20&utm_source=ai-coding-landscape" target="_blank">GPT-5-Codex-Mini</a> - OpenAI, allows roughly 4x more usage than GPT-5-Codex, at a slight capability tradeoff due to the more compact model </code></p>

<p><code> <a href="https://docs.inceptionlabs.ai/get-started/models?utm_source=ai-coding-landscape" target="_blank">Mercury Coder</a> - Inception Labs, dLLM optimized to accelerate coding workflows, streaming, tool use, and structured output with 128K context window </code></p>

<br /><br />
<h3><code>October 2025</code></h3>

<p><code> <a href="https://cursor.com/blog/2-0?utm_source=ai-coding-landscape" target="_blank">Composer</a> - Cursor, 4x faster than similarly intelligent models and built for low-latency agentic coding </code></p>

<p><code> <a href="https://cognition.ai/blog/swe-1-5?utm_source=ai-coding-landscape" target="_blank">SWE-1.5</a> - Windsurf Cognition, a fast-agent frontier-size model with hundreds of billions of parameters that achieves near-SOTA coding performance, 6x faster than Haiku 4.5 and 13x faster than Sonnet 4.5 </code></p>

<p><code> <a href="https://huggingface.co/Salesforce/CoDA-v0-Base?utm_source=ai-coding-landscape" target="_blank">CoDA-1.7B</a> - Salesforce AI Research, diffusion-based language model designed for powerful code generation and bidirectional context understanding </code></p>

<p><code> <a href="https://huggingface.co/Kwaipilot/KAT-Dev-72B-Exp?utm_source=ai-coding-landscape" target="_blank">KAT-Dev-72B-Exp</a> - Kawaipilot, an open-source 72B-parameter model for software engineering tasks, achieves 74.6% accuracy on SWE-Bench Verified when evaluated strictly with the SWE-agent scaffold </code></p>


<br /><br />
<h3><code>September 2025</code></h3>

<p><code> <a href="https://huggingface.co/facebook/cwm?utm_source=ai-coding-landscape" target="_blank">Code World Model (CWM)</a> - AI at Meta, CWM is an LLM for code generation and reasoning that has been trained to better represent and reason how code and commands affect the state of a program or system </code></p>

<p><code> <a href="https://huggingface.co/deepseek-ai/DeepSeek-V3.2-Exp?utm_source=ai-coding-landscape" target="_blank">DeepSeek-V3.2-Exp</a> - DeepSeek, experimental sparse-attention upgrade that halves inference cost while retaining strong code-generation and long-context reasoning </code></p>

<p><code> <a href="https://huggingface.co/zai-org/GLM-4.6?utm_source=ai-coding-landscape" target="_blank">GLM-4.6</a> - Z.ai, features a longer context window, superior coding performance, advanced reasoning, more capable agents, and refined writing versus GLM-4.5 </code></p>

<p><code> <a href="https://www.anthropic.com/news/claude-sonnet-4-5?utm_source=ai-coding-landscape" target="_blank">Claude Sonnet 4.5</a> - Anthropic, the strongest model for building complex agents, the best model at using computers, it shows substantial gains on tests of reasoning and math </code></p>

<p><code> <a href="https://qwen.ai/blog?id=241398b9cd6353de490b0f82806c7848c5d2777d&from=research.latest-advancements-list&utm_source=ai-coding-landscape" target="_blank">Qwen3-Max-Instruct</a> - Alibaba Cloud, the official release further elevates its capabilities — particularly in coding and agent performance </code></p>

<p><code> <a href="https://openai.com/index/introducing-upgrades-to-codex/?utm_source=ai-coding-landscape" target="_blank">GPT‑5-Codex</a> - OpenAI, a version of GPT‑5 further optimized for agentic coding in Codex and trained with a focus on real-world software engineering work </code></p>

<p><code> <a href="https://huggingface.co/moonshotai/Kimi-K2-Instruct-0905?utm_source=ai-coding-landscape" target="_blank">Kimi K2-Instruct-0905</a> - Moonshot AI, updated SOTA model with improved agentic and frontend capabilities and increased context length </code></p>


<br /><br />
<h3><code>August 2025</code></h3>
<p><code> <a href="https://platform.openai.com/docs/models?utm_source=ai-coding-landscape" target="_blank">GPT-5</a> - OpenAI, flagship model </code></p>
<p><code> <a href="https://platform.openai.com/docs/models?utm_source=ai-coding-landscape" target="_blank">GPT-5-mini</a> - OpenAI, fast/cost efficient </code></p>
<p><code> <a href="https://platform.openai.com/docs/models?utm_source=ai-coding-landscape" target="_blank">GPT-5-nano</a> - OpenAI, faster/cost efficient </code></p>
<p><code> <a href="https://www.anthropic.com/claude/opus?utm_source=ai-coding-landscape" target="_blank">Claude Opus 4.1</a> - Anthropic, a drop-in replacement for Opus 4 </code></p>
<p><code> <a href="https://x.com/MistralAI/status/1955316715417382979?utm_source=ai-coding-landscape" target="_blank">Mistral Medium 3.1</a> - Mistral AI, aka Mistral-Medium-2508 - enterprise-grade model excels in coding tasks </code></p>
<p><code> <a href="https://x.ai/news/grok-code-fast-1?utm_source=ai-coding-landscape" target="_blank">Grok Code Fast 1</a> - xAI, a speedy and economical reasoning model that excels at agentic coding, efficient code generation, and execution </code></p>


<br /><br />
<h3><code>July 2025</code></h3>
<p><code> <a href="https://huggingface.co/Qwen/Qwen3-Coder-480B-A35B-Instruct?utm_source=ai-coding-landscape" target="_blank">Qwen3-Coder</a> - Alibaba Cloud, agentic code model </code></p>
<p><code> <a href="https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct?utm_source=ai-coding-landscape" target="_blank">Qwen3-Coder-Flash</a> - Alibaba Cloud, streamlined non thinking agentic code model </code></p>
<p><code> <a href="https://moonshotai.github.io/Kimi-K2/?utm_source=ai-coding-landscape" target="_blank">Kimi K2</a> - Moonshot AI, 1 T-param MoE </code></p>
<p><code> <a href="https://z.ai/blog/glm-4.5?utm_source=ai-coding-landscape" target="_blank">GLM-4.5</a> - Z.ai, An open-source LLM designed for intelligent agents </code></p>
<p><code> <a href="https://mistral.ai/news/codestral?utm_source=ai-coding-landscape" target="_blank">Codestral 25.08</a> - Mistral AI, code model for high-precision fill-in-the-middle (FIM) completion </code></p>
<p><code> <a href="https://mistral.ai/news/devstral-2507?utm_source=ai-coding-landscape" target="_blank">Devstral Medium 2507</a> - Mistral × All Hands AI, high-quality and cost-effective model </code></p>
<p><code> <a href="https://mistral.ai/news/devstral-2507?utm_source=ai-coding-landscape" target="_blank">Devstral Small 1.1 2507</a> - Mistral × All Hands AI, agentic model </code></p>
<p><code> <a href="https://x.ai/grok?utm_source=ai-coding-landscape" target="_blank">Grok 4</a> - xAI, trained with reinforcement learning for native tool use, including code interpreters, making it highly capable for coding and advanced reasoning tasks </code></p>


<br /><br />
<h3><code>June 2025</code></h3>
<p><code> <a href="https://deepmind.google/models/gemini/pro/?utm_source=ai-coding-landscape" target="_blank">Gemini 2.5 Pro</a> - Google DeepMind, flagship model </code></p>
<p><code> <a href="https://deepmind.google/models/gemini/pro/?utm_source=ai-coding-landscape" target="_blank">Gemini 2.5 Flash</a> - Google DeepMind, fast/cost efficient with thinking capabilities </code></p>


<br /><br />
<h3><code>May 2025</code></h3>
<p><code> <a href="https://www.anthropic.com/claude/opus?utm_source=ai-coding-landscape" target="_blank">Claude Opus 4</a> - Anthropic, pushes the frontier in coding, agentic search, and creative writing </code></p>
<p><code> <a href="https://www.anthropic.com/claude/sonnet?utm_source=ai-coding-landscape" target="_blank">Claude Sonnet 4</a> - Anthropic, improves on Claude Sonnet 3.7 across a variety of areas, especially coding </code></p>
<p><code> <a href="https://huggingface.co/deepseek-ai/DeepSeek-R1-0528?utm_source=ai-coding-landscape" target="_blank">DeepSeek-R1-0528</a> - DeepSeek, OSS reasoning model </code></p>


<br /><br />
<h3><code>April 2025</code></h3>
<p><code> <a href="https://platform.openai.com/docs/models?utm_source=ai-coding-landscape" target="_blank">o3</a> - OpenAI, preview reasoning model </code></p>
<p><code> <a href="https://platform.openai.com/docs/models?utm_source=ai-coding-landscape" target="_blank">o4-mini</a> - OpenAI, compact model </code></p>
<p><code> <a href="https://platform.openai.com/docs/models?utm_source=ai-coding-landscape" target="_blank">GPT-4.1</a> - OpenAI, flagship model with 1M token context window </code></p>
<p><code> <a href="https://llama.meta.com/get-started/?utm_source=ai-coding-landscape" target="_blank">Llama 4 Maverick</a> - Meta, code-tuned model </code></p>
<p><code> <a href="https://llama.meta.com/get-started/?utm_source=ai-coding-landscape" target="_blank">Llama 4 Scout</a> - Meta, open-weight model </code></p>
<p><code> <a href="https://huggingface.co/JetBrains/Mellum-4b-base?utm_source=ai-coding-landscape" target="_blank">Mellum</a> - JetBrains, 4-B param OSS model </code></p>

<br /><br />
<h3><code>March 2025</code></h3>
<p><code> <a href="https://huggingface.co/deepseek-ai/DeepSeek-V3-0324?utm_source=ai-coding-landscape" target="_blank">DeepSeek-V3-0324</a> - DeepSeek, improved V3 version </code></p>


<br /><br />
<h3><code>February 2025</code></h3>
<p><code> <a href="https://blog.google/technology/google-deepmind/gemini-model-updates-february-2025/?utm_source=ai-coding-landscape" target="_blank">Gemini 2.0 Flash</a> - Google DeepMind, multimodal for high-volume high-frequency tasks </code></p>
<p><code> <a href="https://www.anthropic.com/news/claude-3-7-sonnet?utm_source=ai-coding-landscape" target="_blank">Claude 3.7 Sonnet</a> - Anthropic, first hybrid reasoning model and state-of-the art for coding </code></p>
<p><code> <a href="https://x.ai/grok?utm_source=ai-coding-landscape" target="_blank">Grok 3</a> - xAI, coding capable model </code></p>



<div> &nbsp;</div>


<br /><br />
*** SOURCE: joylarkin/AI-Coding-Landscape - https://github.com/joylarkin/AI-Coding-Landscape

