# Reading list

*What is worth reading, checked rather than remembered.*

> **Last reviewed 2026-08. Confidence: high on the links**, every one of
> which was checked with a live request on 2026-08-24, and **not a claim
> about the content behind them**.

<br>

---

<br>

## The standard this page holds itself to

**Every link here returned a response on 2026-08-24.** That date is on the
page because a reading list is a perishable artifact and one that does not
say when it was checked is asking you to trust it indefinitely.

<br>

**Nothing is listed because it is famous.** Four entries that were on the
repo's resource files are gone from this page: they 404 and there is no
successor. A dead link in a curated list is worse than an absent one,
because it costs the reader a click to learn what the curator could have
learned once.

<br>
<br>

## Papers and research

**Adaptation of Agentic AI** · Jiang, Lin, Shi et al., arXiv:2512.16301v1,
18 Dec 2025 · [arXiv](https://arxiv.org/abs/2512.16301) · [companion
repo](https://github.com/pat-jj/Awesome-Adaptation-of-Agentic-AI)

The taxonomy of what actually changes in an agentic system. CC BY-NC-ND, so
read it at the source. [What we do with it](Adaptation-Is-Change-Control).

<br>

**Papers With Code, retrieval-augmented generation** ·
[paperswithcode.com](https://paperswithcode.com/task/retrieval-augmented-generation)

Leaderboards and implementations rather than prose. Useful when you need to
know whether a claimed result has code behind it.

<br>
<br>

## Libraries worth knowing by name

| | What it is | Why it is here |
|---|---|---|
| **[sentence-transformers](https://github.com/UKPLab/sentence-transformers)** | Sentence embeddings, many pretrained models | The default answer for general-purpose embeddings |
| **[deepeval](https://github.com/confident-ai/deepeval)** | An evaluation framework for LLM output | Evaluation you can put in CI, which is the only kind that survives |

<br>

> **⚠️ Two corrections carried from `resources/`.** Both of these were
> listed under the wrong URL and both 404 today. `sentence-transformers`
> lives under **UKPLab**, not under its own name; `deepeval` lives under
> **confident-ai**. The second one is worse than a moved repo: the repo's
> `community-repos.md` ships a clone command reading
> `github.com/`**`YOUR-USERNAME`**`/deepeval`, **a template placeholder that
> was published and never filled in.**

<br>
<br>

## Vendor and platform material

| | What it is |
|---|---|
| **[awslabs/generative-ai-cdk-constructs](https://github.com/awslabs/generative-ai-cdk-constructs)** | CDK constructs for deploying generative AI workloads, RAG included. **Moved from `aws-samples`** |
| **[databricks-demos/dbdemos-notebooks](https://github.com/databricks-demos/dbdemos-notebooks)** | The demo notebooks, including the RAG chatbot with evaluation. **Replaces `llm-rag-chatbot`, which is gone** |
| **[databricks-industry-solutions](https://github.com/databricks-industry-solutions)** | Vertical reference implementations |

<br>

**Vendor documentation is deliberately not listed by deep link.** Deep links
into vendor docs are the single largest source of rot in the repo's existing
resource files: the Anthropic RAG guide URL that was listed has moved, and
the same will happen to any replacement. **Link to the docs root and let the
reader search**, or cite the concept and not the page.

<br>
<br>

## Market and industry figures

**Read these with the repo's [evidence standard](Framework-Spine) in hand.**
Every entry below is a vendor or analyst publication with an interest in the
number it reports.

<br>

Gartner's press releases on generative-AI project abandonment and on AI
project longevity, the RAND report on why AI projects fail, and McKinsey's
State of AI are all cited in the repo's resource files and **all four block
automated checking**. They were confirmed to exist by hand and are listed
here without deep links to their landing pages, because an analyst URL is a
redirect waiting to happen.

<br>

**The rule that matters more than the list:** a figure is publishable when
someone else could re-derive it from a source you name. An analyst press
release is a source you can name. It is not a source anyone can re-derive.

<br>
<br>

## Community

[r/MachineLearning](https://www.reddit.com/r/MachineLearning/) ·
[r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/)

Both block automated checks and both resolve in a browser.

<br>

**Two YouTube channels were dropped.** The handles listed in
`further-reading.md` for the MLOps Community and for an AI engineering
channel both 404, and no successor handle resolved under the obvious
spellings. A channel that has been renamed is not findable from a dead
handle, and guessing at a replacement is how a reading list starts
recommending the wrong thing.

<br>
<br>

## What was checked, and what it found

| | |
|---|---|
| Links in `resources/` on 2026-08-24 | **122** |
| Resolved | **105** |
| Dead, dropped | **4** (two YouTube handles and one Databricks demo repo with no successor; one vendor doc deep link whose successor exists but is deliberately not deep-linked) |
| Dead, successor found and used here | **3** (`sentence-transformers`, `deepeval`, `generative-ai-cdk-constructs`) |
| Bot-blocked, confirmed by hand | **7** (analyst, research and community sites) |
| Timed out | **2** |

<br>

**The `resources/` files themselves have not been edited.** Fixing them is a
change to the public repo and needs a separate pass and your yes. This page
is what a reader should be given in the meantime.

<br>
<br>

## What is not verified

**"Resolves" means the server answered, not that the content is still what
the link description says.** An HTTP 200 on a moved-and-redirected page is a
weaker signal than it looks, and this check does not distinguish them.

<br>

**The bot-blocked entries were confirmed to exist, not read.** A 403 to an
automated request is not evidence of anything except that the site blocks
automated requests.

<br>

**This list is deliberately short.** The four `resources/` files hold
roughly a hundred more working links. Most are fine and none of them earned
a place on a curated page by working.

<br>
<br>

<sub><a href="Home">Back to Home</a> · <a href="Published-Tools">What is
published</a></sub>
