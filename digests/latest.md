*AI Builders Digest — December 18, 2026*


*X / TWITTER*

*Boris Cherny* (engineer, Anthropic / Claude team)
Coined a term worth stealing: *Tech Credit* — the opposite of tech debt. As models accelerate, engineers are increasingly deferring features to "a future model that will do it better," rather than building them now. "Because product overhang is large, an hour of engineering time shipping something is often more valuable than an hour spent making slow progress on a problem that a future model will be able to make quick work of." He also floated "tech deflation" as a parallel framing.
<https://x.com/bcherny/status/2133385146942529738|Tech Credit thread> • <https://x.com/bcherny/status/2133392876956704898|Tech deflation>

*Sam Altman* (CEO, OpenAI)
Flexing Astra 6.3: "We were promised flying cars, so we made 6.3 Astra which can make you a mini flying car from a 140 character prompt. (And several hundred dollars of spend authorization on your credit card for parts, motors, etc.)" Two tweets, one very good bit.
<https://x.com/sama/status/2133338112294302061|Flying car tweet> • <https://x.com/sama/status/2133338224638742597|Follow-up>

*Josh Woodward* (VP, Google Labs / Gemini / Google AI Studio)
Two big updates: Gemini agents can now be set as the system default — users demanded it within 24 hours of launch and it shipped the same day. Separately, NotebookLM's Audio Overviews got a major upgrade with "Immersive Audio" — now supports music, sound effects, and up to 10 configurable hosts with defined roles. Rolling out to Pro/Ultra users on mobile and web now.
<https://x.com/joshwoodward/status/2133435077417943283|Gemini agent set as default> • <https://x.com/joshwoodward/status/2133262953063534669|Immersive Audio Overviews>

*Amjad Masad* (CEO, Replit)
Replit acquired the Cline team — the VS Code coding agent that pioneered agentic coding in the open. Masad credits them for showing "what coding agents could do" in public. Replit also just shipped Code Reviews for agents.
<https://x.com/amasad/status/2133238550019653859|Welcoming Cline to Replit> • <https://x.com/amasad/status/2133349175890940399|Code Reviews>

*Thariq* (engineer at OpenAI; formerly Claude Code at Anthropic)
Pushing back on the automation frame: "The goal of agents shouldn't be to automate creativity, but to enable entirely new creative processes." Specifically talking about Codex letting people bring their own sketches, mocap footage, PSDs, beats — and build on them. "It doesn't have to be slop."
<https://x.com/trq212/status/2133367730829152601|Agents and creativity>

*Guillermo Rauch* (CEO, Vercel)
Three moves: (1) Hired Mark Mildenberger as CLO — former Chief Counsel at AWS who watched quarterly revenue grow from under $1B to $46B over 14 years. (2) Expanding collaboration with SI companies on an open standard for agent extensibility. (3) Shared a writeup on how Vercel's team diagnosed a Linux kernel bug affecting deployment speed, patched it, and contributed the fix upstream.
<https://x.com/rauchg/status/2133355992280887723|CLO hire> • <https://x.com/rauchg/status/2133315860152631532|Agent extensibility> • <https://x.com/rauchg/status/2133314906212745528|Linux kernel fix>

*Garry Tan* (President & CEO, Y Combinator)
Shared his current model meta: "Astra 6.3: CEO and science researcher. Gemini Neon: software engineer. Opus 5.5: curmudgeon engineering manager and adversarial neckbeard." Also building a voice AI agent using Gemini Decisions 2 API — "Some days I literally feel like I'm building the computer in Her." Plus a note that AGI is already making strides in historical research.
<https://x.com/garrytan/status/2133403410716312054|Model meta> • <https://x.com/garrytan/status/2133334907284070621|Voice AI agent> • <https://x.com/garrytan/status/2133234439698416061|AGI + history>

*Dan Shipper* (CEO, Every)
Vibe shift: Astra 6.3 in Persistent mode is winning over the Every team after initially being unimpressed. "It's starting to feel weird not being able to say 'go work on this for 6 hours.'" Long-horizon capability is what's moving the needle.
<https://x.com/danshipper/status/2133336668480421945|Astra 6.3 Persistent mode>

*Aditya Agarwal* (General Partner, SPC; Co-Founder, Bevel Health)
SPC is doubling down on frontier tech, explicitly refocusing away from AI-wave me-too startups. They raised $575M, are starting with $500K in compute credits per company, and will offer dedicated GPU clusters in 2027. Used Goodfire AI's $200M raise — which started from a Llama 3.3 "pirate mode" demo — as proof that weird-looking bets are worth backing early.
<https://x.com/adityaag/status/2133263628061049275|SPC frontier refocus>

*Claude* (Anthropic official account)
Two product highlights: Radical Health uses Claude to give cancer patients anywhere in the US access to expert oncologist second opinions plus 24/7 nursing support. Separately, Claude for Outlook is now generally available on all paid plans, joining Excel, PowerPoint, and Word — with new redlining in Word and faster deck building in PowerPoint.
<https://x.com/claudeai/status/2133299265791316265|Radical Health case study> • <https://x.com/claudeai/status/2133249367868092649|Claude for Outlook GA>

*Peter Yang* (AI educator and content creator)
Predicts this holiday break could produce a "Claude Code moment" for one of the labs — OpenAI, Anthropic, Google, or Meta are all racing to have a breakout viral adoption moment. "I don't think the shipping is slowing down anytime soon."
<https://x.com/petergyang/status/2133382542690857284|Holiday shipping race>

*Swyx* (host, Latent Space Pod; partner at smol.ai and Cognition)
Spotted a bot account on the Latent Space YouTube channel that accidentally leaked its own system prompt — and asked why people are building these kinds of bots in the first place.
<https://x.com/swyx/status/2133250191809712613|Bot leaking its prompt>


*PODCASTS*

*Latent Space — 🔬 A GPU for Biology — Adrian Veres & Sam Sinai, Dyno Therapeutics*

*The Takeaway:* Dyno Therapeutics has built a multiplexed experiment + ML pipeline that can skip year-long, million-dollar drug discovery experiments — and their biology-meets-AI playbook is a blueprint for making genetic medicine as modular and fast-moving as software.

Adrian Veres (CSO) and Sam Sinai (Head of ML) co-founded Dyno to solve gene therapy's oldest bottleneck: delivery. Gene therapies need protein shells called capsids to carry genetic instructions into specific organs. Getting them to the right place without triggering an immune response is enormously hard. Dyno's core insight was to test hundreds of thousands of capsid variants simultaneously in a single experiment — using DNA barcodes to track which variants went where in a primate's body. They call it multiplexing, and frame it as biology's equivalent of GPUs: massive parallelism instead of sequential single-threaded experiments.

"You have this sequence and you have this map... did it go to the brain, to the liver, to the lung, the kidney, everywhere? That becomes an amazing AI problem."

Their ML system (called LEAP) trains on this dense experimental data and directly proposes capsid candidates that outperform anything a human scientist could design from the same data — and do it at a fraction of the time and cost. A key point: they're doing _design_, not just directed evolution (selective breeding over rounds). Half of LEAP's outputs are better than anything previously seen, in roughly 20 attempts.

Dyno has also built open-weight protein design models (Psi) and an internal agentic platform (Phi) that lets wet lab scientists run ML experiments through natural language — no code required. On frontier model evals: they benchmarked Claude Opus 5.5 on their internal biology challenges, and Sinai says it "crushes it at this point, beyond any human level ability."

The bigger vision is "genetic agency" — giving people surgical-level control over their genes the way surgery gave us control over anatomy. That includes rare diseases affecting only a handful of people globally: "We are actually gonna cure it in everybody who has it. Easier when there's twelve people who have it."

<https://www.youtube.com/@LatentSpacePod|Latent Space on YouTube>

---
Generated through the Follow Builders skill: https://github.com/mc-buckets/follow-builders
