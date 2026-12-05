AI Builders Digest — December 5, 2026

*X / TWITTER*

*Swyx* — AI engineer, Latent Space podcast host
Swyx announced the new Latent Space episode "Deep Dive on Grok Bot 1.0," featuring Lauren Tan and Matt Palmer from SpaceX SI at AIE Code. The episode covers what happens when entire teams run AI bots simultaneously — bot-to-bot collaboration in Slack, the transition from "agents" to "bots," and 11,000 PRs shipped in a single month at GroqBot. Separately, Latent Space is hiring full-time reporters, producers, and researchers to cover startups, enterprise, and model/product reviews (SF preferred, US remote ok).
• <https://x.com/swyx/status/2128724609763877013|Episode announcement>
• <https://x.com/swyx/status/2128659841426325550|Latent Space hiring>

*Thibault Sottiaux* — Codex & ChatGPT at OpenAI
His cryptic tweet "My dot just confirmed that the reset is done" went massively viral (10,600+ likes, 241 retweets) — suggesting something significant in motion at OpenAI Codex. He followed up quoting another post with "Actually, make it $1M." Context from the quoted tweet wasn't available, but the engagement signals this is a big moment.
• <https://x.com/thsottiaux/status/2128395632465576043|Viral "reset" tweet>
• <https://x.com/thsottiaux/status/2128718792188703039|"Make it $1M" follow-up>

*Peter Yang* — AI content creator
Yang published an essay arguing AI is disrupting media the same way it disrupted software. His key observations: creators now need to serve two audiences (humans want TL;DRs, AI agents will read 100+ pages); paywalls face a churn ceiling; and agents are coming for ad and sponsorship revenue too. His recommendation: move content up Maslow's hierarchy toward emotion and belonging — real human connection becomes _more_ valuable, not less, in a world where you can't tell humans from agents. He also flagged that Anthropic is outpacing OpenAI by 12 spots on Ramp's fastest-growing AI tools list.
• <https://x.com/petergyang/status/2128547882261532843|AI disrupting media essay>
• <https://x.com/petergyang/status/2128634684859097546|Anthropic vs OpenAI on Ramp>

*Google Labs* — Google's AI tools and experiments
Launched *Pillowfort*, an experimental game creation canvas that turns ideas or hand-drawn sketches into playable, remixable 2D & 3D games. Credits were reset for existing users to keep them building, and a holiday-themed game challenge is now live. Available for 18+ in supported countries.
• <https://x.com/GoogleLabs/status/2128554301614420249|Pillowfort launch>
• <https://x.com/GoogleLabs/status/2128600927053758801|Holiday game challenge>

*Amjad Masad* — Replit CEO
Masad reported that Replit users are now deploying Agent on week-long projects with real success — "AI now feels like a true teammate." He also announced Replit-hosted apps now include post-quantum encryption by default.
• <https://x.com/amasad/status/2128602747851116555|Agent for week-long projects>
• <https://x.com/amasad/status/2128710373033619560|Post-quantum encryption default>

*Guillermo Rauch* — Vercel CEO
Rauch published a field guide on surviving the post-quantum cryptography transition, covering the real impact on the web, data, auth, and cryptocurrencies — and built and open-sourced a tool to check your site's post-quantum readiness. On the infrastructure side, Vercel is testing P-384 certificates on its CDN, currently scoring 96/100 on PQ readiness (the remaining 4 points require native PQC certificates that browsers and CAs are targeting for 2027). Interested parties can DM to join the beta.
• <https://x.com/rauchg/status/2128588951602811012|Post-quantum field guide + open source tool>
• <https://x.com/rauchg/status/2128619417483592118|P-384 certificate beta>

*Aaron Levie* — Box CEO
Levie flagged post-quantum security as an urgent enterprise priority, calling it something "every enterprise should assume is about to be a very big deal," and confirmed Box is accelerating its own transition.
• <https://x.com/levie/status/2128393047834816869|Post-quantum urgency for enterprises>
• <https://x.com/levie/status/2128654817367363949|Box accelerating PQ security>

*Garry Tan* — YCombinator President & CEO
Brief posts this cycle — noted that YC Demo Day remains one of the most powerful venues for founders to close seed rounds, with "many such stories" from recent Demo Day. No major announcements.
• <https://x.com/garrytan/status/2128558708741525776|YC Demo Day on seed rounds>

*Matt Turck* — FirstMark Capital VC
Published a wide-ranging conversation with Nate Lambert covering Google's AI comeback, Anthropic's culture and safety blind spots, Dario's essay on pacing the frontier, the case for and against open-source models, and US-China AI dynamics. One notable prediction: a biology breakthrough in 2027 powered by AI. Also posted brief thoughts on a new investment in Pangram.
• <https://x.com/mattturck/status/2128599927366300118|Google comeback & AI landscape podcast>
• <https://x.com/mattturck/status/2128557656373895236|Pangram investment>

*Nikunj Kothari* — FPV Ventures partner
Wrote a sharply worded post calling out how often founders misrepresent basic financial metrics — ARR that doesn't match cash collected, "18-month runway" built on optimistic contracted revenue, and "profitability" that excludes hundreds of thousands in monthly burn. His message: creative accounting might win a headline, but it costs you reputation when real due diligence hits. His DMs flooded with others sharing similar experiences. Also flagged Railway's strong showing on Ramp's list (used by 4% of tracked businesses) as genuinely impressive.
• <https://x.com/nikunj/status/2128534336895111609|On startup metric inflation>
• <https://x.com/nikunj/status/2128648091540865518|Railway on Ramp's list>

*Aditya Agarwal* — SPC General Partner
Congratulated Baseten on its latest funding round, noting the company started at SPC in 2019 when BERT and GPT-2 "still felt like toy demos." His take: "Inference is going to be the biggest market ever created."
• <https://x.com/adityaag/status/2128541316476772715|Baseten funding & inference market>

*Claude* — Anthropic's AI assistant
Two significant product announcements: Personal Finance in Claude rolled out to 100% of US Pro, Max, and Ultra users in beta. And Claude is now available on Apple Watch — start a voice conversation or continue a recent one from your wrist.
• <https://x.com/claudeai/status/2128554320027066723|Personal Finance in Claude beta>
• <https://x.com/claudeai/status/2128507514912407674|Claude on Apple Watch>


*PODCASTS*

*Latent Space — Deep Dive on Grok Bot 1.0*

_The Takeaway:_ When your whole team has a bot and those bots can coordinate with each other in Slack, you stop thinking about AI tools and start thinking about AI coworkers.

Lauren Tan and Matt Palmer, engineers at SpaceX SI (formerly Cursor), sat down at AIE Code to unpack GroqBot 1.0 — a release bundling multiplayer bots, Slack/Teams integration, proactive meeting attendance, and expanded computer use. The conversation is less a feature walkthrough and more a window into how two of the product's heaviest users actually think about personal AI agents.

The most underrated power move, per both: _connectors_. Connect your bot to everything — email, calendar, Slack, bank account — so it can pull context proactively instead of waiting for you to copy-paste. Lauren runs 10–15 bots that coordinate with each other; she described bots that surface things she missed in a meeting she couldn't attend and hand that context to her Cursor cloud agents. Matt's #1 practical tip is a one-sentence "In Your Own Words" skill: *"The bottleneck has really become intent. Does the agent actually understand what you said, and is it building the right thing?"* Having the agent repeat your request back before running for hours prevents compounding misunderstandings.

A less-obvious insight on skills: having too many (~100 is a practical ceiling) starts polluting the agent's context window in non-obvious ways — the existence of one skill can interfere with another even when they're unrelated. Lauren's PStack addresses this with a `disable_model_invocation` front-matter flag so most skills are opt-in, not ambient. Her prediction: as models improve, PStack will shrink and eventually disappear — its principles absorbed directly into model behavior. Skills are a temporary bug fix for what models don't yet do by default.

On personal use beyond coding: managing family calendars, tracking a small coffee shop's invoices, running a family newsletter. *"If I didn't have this thing for like a week, I'd be cooked."*

<https://www.youtube.com/watch?v=v5IJwVnTxzg|Watch on YouTube>


Generated through the Follow Builders skill: https://github.com/mc-buckets/follow-builders
