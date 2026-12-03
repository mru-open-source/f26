# Controversies & bad actors in Open Source

---

## 1. Free and Open Source Software (FOSS) is Political

Open source sits at the intersection of **Free Software** and **Capitalism**. Some history that shaped FOSS (it gets political): 

<p align="center">
    <img src="../img/nov-25-venn-diagram-1.png" alt="Diagram description" width="50%" />
</p>

We have a timeline of things happening that got us to today. Bill Gates writes an [open letter](https://upload.wikimedia.org/wikipedia/commons/f/f9/Bill_Gates_Letter_to_Hobbyists_ocr.pdf) (the 70s). Richard Stallman (RMS) founds the [GNU project](http://gnu.org/) (the 80s). Eric S. Raymond (ESR) founds the [Open Source Initiative](https://opensource.org/) (the 90s). Wikipedia launches [sparking controversies around trustworthiness](https://en.wikipedia.org/wiki/History_of_Wikipedia#Controversies). The [dot-com bubble](https://en.wikipedia.org/wiki/Dot-com_bubble) and the [2008 housing crisis/recession](https://en.wikipedia.org/wiki/2008_financial_crisis) happened, so companies began [embracing open source](https://dri.es/is-open-source-recession-proof) to cut costs. Open source goes mainstream and Google Chrome ([partially open source](https://opensource.google/)) overtakes Firefox and IE, Microsoft [acquires GitHub](https://news.microsoft.com/announcement/microsoft-acquires-github/), and Big Tech actively contributes back to open source (the 2010s).

---

## 2. Codes of Conduct

As FOSS grew, building open communities based on trust and shared values proved difficult, making formal **Codes of Conduct** necessary. So [Coraline Ada Ehmke](https://en.wikipedia.org/wiki/Coraline_Ada_Ehmke) created the [Contributor Covenant](https://www.contributor-covenant.org/), establishing  clear community standards.

There were famous controversies in FOSS:
* **RMS:** Removed and reinstated from leadership roles; a [petition to remove](https://rms-open-letter.github.io/) him gained traction due to improper behaviour.
* **ESR:** Banned from his own [foundation's mailing lists](https://www.i-programmer.info/news/136-open-source/13535-co-founder-of-osi-banned-from-.html).
* **Linus Torvalds:** [Temporarily stepped away](https://gizmodo.com/linux-founder-takes-some-time-off-to-learn-how-to-stop-1829105667) from the Linux Foundation.

---

## 3. Hacktivism: `node-ipc` Case Study

Adding **Activism** to the Free Software + Capitalism Venn diagram creates the intersection of **Ethical Open Source**.

<p align="center">
    <img src="../img/nov-25-venn-diagram-2.png" alt="Diagram description" width="50%" />
</p>

* **2022 Incident:** maintainer of `node-ipc` added a dependency [`peacenotwar`](https://www.npmjs.com/package/peacenotwar).
  * **Impact:** Users visiting updated websites had a text file (`WITH-LOVE-FROM-AMERICA.txt`) placed on their desktops with a message about peace.
  * **Escalation:** Evidence suggests certain versions overwrote files with heart emojis for users visiting from Russia.
* **May 2026:** Same package was [compromised](https://github.com/RIAEvangelist/node-ipc/issues/15) again.

> Sources: [bleeping computer](https://www.bleepingcomputer.com/news/security/big-sabotage-famous-npm-package-deletes-files-to-protest-ukraine-war/), [snyk](https://snyk.io/blog/peacenotwar-malicious-npm-node-ipc-package-vulnerability/), [ars technica](https://arstechnica.com/information-technology/2022/03/sabotage-code-added-to-popular-npm-package-wiped-files-in-russia-and-belarus/)

---

## 4. Bad Actors: `xz utils` Case Study

A major supply-chain attack that highlighted maintainer burnout and social engineering vulnerabilities in open source.

### Background & Takeover
* **2005–2009:** `.xz` compression format developed; grew widely popular under maintainer **Lasse Collin**.
* **2021:** GitHub account `JiaT75` (**Jia Tan**) is created and starts submitting small, helpful patches to build community trust.
* **2022–2024:** Aided by suspected fake accounts applying pressure, Jia Tan manipulates the maintainer into handing over maintainership of `xz utils`. *(Note: The attacker likely did not act alone.)*

### The Attack & Discovery (Spring 2024)
* **Feb 2024:** Jia Tan merges binary "test files" containing a backdoor targeting patched Linux SSH builds, allowing arbitrary remote command execution without logging in.
* **Feb 24:** Activation script is hidden inside the distribution code.
* **Mar 27:** Under pressure from "friends," Debian updates `xz utils`.
* **Mar 28 (not all heroes wear a cape):** **[Andres Freund](https://www.linkedin.com/in/andres-freund/)** (a PostgreSQL developer) [notices](https://mastodon.social/@AndresFreundTec/112180083704606941) unusual Valgrind messages and high CPU usage, investigates, and [uncovers the backdoor](https://www.openwall.com/lists/oss-security/2024/03/29/4) just in time to prevent it from rolling out to stable/non-test systems, effectively saving the internet.

> **Question: *What was the root cause of all this?***: unpaid/overwhelmed solo maintainers, social engineering, and lack of institutional support for critical infrastructure.


### Similar attack (LiteLLM)
* LiteLLM was subject of a similar [attack](https://www.trendaisecurity.com/en/resources-insights/trendai-security-blog/inside-litellm-supply-chain-compromise) back in spring 2026

---

## 5. 2020s: The Rise of LLMs & AI in Open Source

Take a look at the Venn diagram, **AI** is currently pulling from **Free Software** toward **Capitalism**.

<p align="center">
    <img src="../img/nov-25-venn-diagram-3.png" alt="Diagram description" width="50%" />
</p>


* **2021:** [GitHub Copilot](https://blog.github.com/news-insights/product-news/introducing-github-copilot-ai-pair-programmer/) launches in 2021. Between 2022–2024 AI shifts from "entertaining" to "pervasive"; [Cursor](https://en.wikipedia.org/wiki/Cursor_(company)) launches. In early 2025 ["vibe coding"](https://x.com/karpathy/status/1886192184808149383) is born. Later 2025 Claude Code and OpenAI Codex launch; developers offload even more coding tasks. Now in 2026 there's this debate over whether ["coding is solved."](https://www.lennysnewsletter.com/p/head-of-claude-code-what-happens)

### Community Responses (Spectrum: *"Let's goooo"* → *"No way"*)
* **OSI:** Released an [*Open Source AI Definition*](https://opensource.org/ai/open-source-ai-definition) focused on defining openness for AI models (not just LLMs).
* **GNU Project:** Focused on [legal concerns](https://gcc.gnu.org/ai-policy.html) and protecting [copyleft](https://gnu.support/large-language-models-llm/The-LLM-Freedom-Manifesto-Open-Weight-Models-and-User-Responsibility-128595.html).
* **Software Freedom Conservancy:** Released [guidelines](https://sfconservancy.org/llm-gen-ai/llm-backed-generative-ai-recommendations.html) on LLM contributions.
* **Case Study:** The [matplotlib](https://github.com/matplotlib/matplotlib/pull/31132) AI contribution controversy.

### The Maintainer's Dilemma
* **Increased Burden:** [Evidence](https://dl.acm.org/doi/full/10.1145/3793302.3793597) shows AI (and "AI slop") is increasing the review burden on maintainers.
* **Adaptation:** The Linux Kernel has [accepted AI](https://docs.kernel.org/process/coding-assistants.html) by using a customized [review agent](https://cloud.google.com/blog/products/application-development/lessons-from-building-sashiko-an-agentic-code-review-system) to help ease the workload.
* **Developer Sentiment:** Many developers feel sad about how AI is changing the craft of software development.
    * > Sources: [mondobe](https://mondobe.com/ai-makes-me-sad), [ycombinator](https://news.ycombinator.com/item?id=48026211), [artificial worlds](https://artificialworlds.net/blog/2026/09/11/feeling-sad-about-ai/), [Simon Willison](https://simonwillison.net/2026/Sep/11/feeling-sad-about-ai/)
