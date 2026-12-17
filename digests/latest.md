*AI Builders Digest — December 17, 2026*


*X / TWITTER*

*Swyx* — Latent Space / smol.ai

Swyx covered the rise of TerminalBench, Harbor, and the newly launched Manifest (the company behind hosted Harbor for agent evals). He called it out in February as "probably going to be a company someday" — today it's official.
https://x.com/swyx/status/2132969891343090109


*Josh Woodward* — VP, Google Labs

Google Labs had a banner launch day. Woodward announced *Gemini Decision 2*, a multimodal decision model that handles text, audio, and PDFs in a single pass across 256K context. It's now #1 on the Artificial Analysis Decision Index, priced at $0.10/input and $0 for output, with 143ms median latency — built to replace slow custom classifiers. Available now via the Gemini API as `gemini-decision-2`.
https://x.com/joshwoodward/status/2132967719947633087

He also launched *Lyria 4* ("Nano Banana for music"), a co-production music model that enables conversational editing of stems, genres, and lyrics; lyric translation in 28 languages; turning a hummed melody into an instrument; and studio-grade 48kHz tracks up to 5 minutes. Available in Google Flow Music and the Gemini API. <https://flow.google.com|Google Flow Music>
https://x.com/joshwoodward/status/2132899782121365980


*Thibault Sottiaux* — Codex & ChatGPT at OpenAI

Sottiaux posted a brief but high-engagement demo (8,300+ likes): skydiving + GPT-6.3 Astra in persistent mode. No further detail — the post appears to be a video or image showing the experience.
https://x.com/thsottiaux/status/2132943121143239029


*Peter Yang* — AI tutorials creator

Yang pushed back on the vibe-coding game trend with hard-won advice from 3 years analyzing top Roblox games: before you let AI generate anything, nail your core gameplay loop (the central cycle that makes the game fun, e.g. explore → fight → upgrade) and your progression system (XP, skill trees, leveling). Most AI-generated games he sees are "just optimized for graphics and engagement on X" — beautiful and boring. Great framing for anyone shipping games with AI tools.
https://x.com/petergyang/status/2132996647269605812


*Thariq* — OpenAI (formerly Claude Code at Anthropic)

A single data point that says a lot about where the culture is heading: the top two streams on Twitch are vibe coding sessions.
https://x.com/trq212/status/2133000468104413515


*Amjad Masad* — CEO, Replit

Masad confirmed that nearly all work at Replit is now done inside Replit itself — "mega-bootstrapping." He also shared a Replit Missions success story: agents rewrote Replit's own billing infrastructure, making it 9x faster for the largest customers, reducing database writes by 77%, and formally proving the billing math correct using the Lean theorem prover. Using your own AI agents to improve your own infrastructure is a strong dogfood signal.
https://x.com/amasad/status/2132897122131612024
https://x.com/amasad/status/2132894608556486732

On a more cosmic note (3,000+ likes): "If the universe will eventually be teeming with an astronomical number of digital minds, why do we find ourselves alive at the precise moment we're about to create the first one?"
https://x.com/amasad/status/2132865247400616144


*Aaron Levie* — CEO, Box

Levie wrote a sharp analysis on the coming agent-first infrastructure wave. The core argument: agents today inherit all the friction of tools built for humans — they work serially, slowly, one thing at a time. The real shift comes when tools are rebuilt specifically for agents: 100x faster, parallelized, with no UX overhead humans needed. He sees early signs in search, finance, infra, and coding: "The internet and software will largely be built primarily for agents to be productive over time." Any category where agents can usefully parallelize work gets rebuilt.
https://x.com/levie/status/2133084083085312409


*Dan Shipper* — CEO, Every

Shipper appeared on Greg Isenberg's podcast to talk about Skydive, Every's AI product.
https://x.com/danshipper/status/2133008825062162606


*Claude* — Anthropic

Three announcements from Anthropic:

- *Salesforce integration now GA* — New skills for Marketing, Revenue Cloud, and B2B Commerce alongside Sales, available on Team and Enterprise plans.
https://x.com/claudeai/status/2132962348159676551

- *Claude usernames and profiles for Max users* — Users can now claim a username, share artifacts they've made, and browse what others are building.
https://x.com/claudeai/status/2132933995763511721

- *Claude Science folding into the main Claude app* — The standalone Claude Science app sunsets tomorrow for Pro/Max/Ultra/Team plans (Jan 8 for Enterprise). Projects, chats, files, and project memory migrate at any time.
https://x.com/claudeai/status/2132915468659052919


*PODCASTS*

*Latent Space — "How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest"*

_The Takeaway: The de facto standard for AI agent evals is now a company — and it's processing $400M in token spend per week._

Alex Shaw is co-founder of Manifest, the company built around Harbor — the open-source framework for building RL environments and agent evaluations. Shaw previously built Terminal Bench, which started as a dataset of ~80 general-purpose computer tasks for agents before hitting a hard ceiling: no team can cover the full breadth of human knowledge work. That realization drove Harbor: give everyone the same tools used to build Terminal Bench so they can build benchmarks for their own use cases. The timing and abstraction hit at exactly the right moment.

The scale now is striking. Harbor processes over 500 trillion tokens per week through anonymous open-source telemetry — twice the volume of OpenRouter — with $400M in weekly token spend flowing through it. Annualized, that's roughly $20-25B, a meaningful slice of global inference spend.

Harbor's staying power comes from disciplined stability. The core task format has had no major breaking changes since launch. As Shaw puts it, borrowing from Guillermo Rauch: "If you're building infrastructure, breaking changes are the worst possible things you could do to your users." Features have been added (cloud sandbox offloading, multi-step milestone verification, simulated users for multi-turn evals) but the foundation holds.

Manifest's first product is Harbor Hub — hosted infrastructure for what Shaw calls "eval-driven development." The workflow: Publish tasks → Run rollouts → Inspect results → Compare experiments → Rank candidates. The underlying bet: in a world where agents do the implementation, the human role shifts to picking goals and encoding "what good looks like" into verifiable evaluations. Shaw cites Guillermo Rauch calling himself "chief QA officer of Vercel" as the prototype for future developer roles.

One counterintuitive finding: coding agents make 10x engineers into 100x engineers, but don't reliably lift 1x engineers to 10x. The bottleneck isn't implementation — it's judgment.

"Every company should be willing to invest in evaluations because that's ultimately what will determine the competitive advantage of the future."

https://www.youtube.com/@LatentSpacePod


Generated through the Follow Builders skill: https://github.com/mc-buckets/follow-builders
