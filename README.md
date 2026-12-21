# Hi, I'm Rishabh

I like building things, mostly projects and dev tools for the AI era. I study computer science at Penn State, I'm one of 140 students in the first [OpenAI Campus Leads](https://openai.com/student-collective/) cohort, and I spent summer 2026 at Cisco in San Francisco working on AI infrastructure.

More about me at **[rishabhsai.com](https://rishabhsai.com)**.

## Wins

- 🏆 **$10,000, 2nd place** at the AI Strike Team PA Housing Hackathon for [ByRight PGH](https://byright-pgh.vercel.app), which finds which of Pittsburgh's vacant city lots could fit small homes. ([Technical.ly](https://technical.ly/entrepreneurship/easescore-ai-wins-allegheny-county-housing-hackathon-pittsburgh-money-moves/))
- ☁️ **$20K in AWS credits** to build [Atrax](https://atrax.run)
- 📈 **Ran a business doing about $30K a year** with TrendFlip, which used AI to spot underpriced trading cards and collectibles to resell
- 🥇 **1st place** at the University of West London national science fair for AURA, a mental health chatbot for students
- 💸 **Built, raised money for, and sold** [SharePen](https://share-pen.com), an AI writing product

## Tools for building with AI

- **[Atrax](https://atrax.run)**: tell your coding agent what to build, and Atrax deploys it, sets up the database, and shows you what's running.
- **[Glance](https://github.com/rishabhsai/glance)**: lets AI apps read what's on your Mac screen without taking screenshots.
- **[BYOA](https://github.com/rishabhsai/byoa)**: gives every user their own Codex agent in a private sandbox, signed in with their own ChatGPT account.
- **[Mandate Protocol](https://mandate.lol)**: permission slips for AI agents acting on someone's behalf.
- **[NotionBench](https://github.com/rishabhsai/notionbench)**: a test of how well coding agents can build on Notion.
- **[Yap for Cursor](https://github.com/rishabhsai/yap-for-cursor-extension_Voice-To-Text)**: talk instead of type in Cursor and VS Code, all on your own machine. **12,000+ users.**

## Other things I've made

- **[PDFSpacer](https://pdfspacer.com)**: add blank space to any PDF so you have room to write your answers. **2,000+ monthly users.**
- **[mdbar](https://github.com/rishabhsai/mdbar)**: a notes app that lives in your Mac menu bar.
- **[Vrishn](https://github.com/rishabhsai/vrishn-quick-tab-switcher)**: faster tab switching for Chrome-style browsers.

There are more than 35 others on [my projects page](https://rishabhsai.com/projects).

## Open source

I fix bugs in the open source projects that AI runs on. I've had **61 pull requests merged** so far, in projects from:

**Google DeepMind** (MuJoCo, Optax) · **Kubeflow** · **Kubernetes** · **Hugging Face** · **Apple** · **MLX** · **Google** (ADK, Go Cloud, TextFSM, Gemini Cookbook) · **Meta** (dhcplb, Reindeer, Chef cookbooks) · **Envoy** · **Prometheus** · **vLLM** · **llm-d** · **Model Context Protocol** · and more

A few I'm proud of:

- [ogx#6704](https://github.com/ogx-ai/ogx/pull/6704) and [ogx#6716](https://github.com/ogx-ai/ogx/pull/6716): in OGX, the open source Llama Stack, one conversation's chat messages could be written into someone else's. The maintainer called it a real data-corruption fix, and I followed up by rebuilding how messages are stored so it can't happen again.
- [spark-operator#3207](https://github.com/kubeflow/spark-operator/pull/3207): Kubeflow's Spark Operator runs Spark jobs on Kubernetes and can check them against a team's memory quota. It didn't count Scala apps, the default kind, as running on Java, so it added four times the memory overhead Spark really uses and could reject jobs that fit the quota. I moved the check into one shared helper so the two places that use it can't disagree again.
- [kueue#15575](https://github.com/kubernetes-sigs/kueue/pull/15575): Kubernetes Kueue looked up failed machines by the wrong name, so it could miss jobs sitting on a dead one. The fix shipped in two releases.
- [gateway#10674](https://github.com/envoyproxy/gateway/pull/10674): Envoy Gateway only tracked the first of a security policy's auth servers. When the others moved, Envoy kept sending traffic to their old addresses. The maintainers backported the fix into two releases.
- [go-cloud#3866](https://github.com/google/go-cloud/pull/3866): Google's Go Cloud Development Kit has an in-memory database whose all-or-nothing writes weren't. If one write in a batch failed, the ones before it stayed saved.
- [container#2267](https://github.com/apple/container/pull/2267): Apple's `container` tool runs Linux containers on a Mac. `container exec --ulimit` accepted the flag and then silently ignored it, so commands ran without the limits you asked for.
- [vllm#69285](https://github.com/vllm-project/vllm/pull/69285): vLLM is one of the most widely used engines for running AI models. When it was set up under a web address prefix, it reported itself as down while it was scaling, so load balancers could pull it offline. A maintainer approved and merged the fix in under a day.
- [llm-d#4932](https://github.com/llm-d/llm-d-router/pull/4932): llm-d routes AI requests across a Kubernetes cluster. DeepSeek and Granite models turn on reasoning with a different setting than other models, and the router didn't recognize it. It started those requests, cut them off, and sent them again, so the server did the work twice. I later moved the setting into one shared place so the two parts of the router that read it can't drift apart.

[See all of them](https://github.com/pulls?q=is%3Apr+author%3Arishabhsai+is%3Amerged+-user%3Arishabhsai).

## Say hi

[rishabhsai.com](https://rishabhsai.com) · [X](https://x.com/rishabhsaiv) · [LinkedIn](https://linkedin.com/in/rishabh-sai) · [Hugging Face](https://huggingface.co/rishabhsai)
