<p align="center">
  <img src="assets/banner.png" alt="Otto Facebook Page pack: see what gets comments on your Page, then write the month" width="100%">
</p>

<h3 align="center">See what gets comments on your Page, then write the next month of posts.<br><sub>Free: the prompts and skills are MIT licensed, and connecting Otto costs nothing.<br>Built and tested on Claude. The prompts also work in ChatGPT with Otto connected.</sub></h3>

<p align="center">
  <a href="https://ottowebmaster.com/mcp"><img src="https://img.shields.io/badge/Connect%20Otto%20to%20Claude-1E9CF3?style=for-the-badge" alt="Connect Otto to Claude"></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0b0b0b" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/skills-9-0b0b0b" alt="9 skills">
  <img src="https://img.shields.io/badge/prompts-6-0b0b0b" alt="6 prompts">
  <img src="https://img.shields.io/badge/version-0.1.8-0b0b0b" alt="version 0.1.8">
</p>

---

**TL;DR**

- **What:** 6 prompts and 9 skills for a Page: what gets comments, a month of posts, draft replies, and posts from reviews.
- **Why it's different:** A quiet Page is judged by post type, not by pretending one post is a pattern. Names from reviews are used only when you say the reviewer agreed.
- **What you get:** One post to make this week, then a 12-row month you can copy onto the Page.
- **Start:** Connect the Page, then paste prompt 1 in [PROMPTS.md](PROMPTS.md).
- **Cost:** free. The prompts and skills are MIT licensed, and connecting Otto to Claude or ChatGPT costs nothing. The few steps that need Otto Pro are named under [Good to know](#good-to-know).

## See it

Ask what gets comments and shares on your Page.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/result-dark.webp">
  <img src="assets/result-light.webp" alt="Demo Page review for Maria's bakery: counter photos at 12,300 views marked more, weekend offers at 2,740 marked less, one loaf post to make this week">
</picture>

A month of posts comes back as a table you approve.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/next-dark.webp">
  <img src="assets/next-light.webp" alt="Demo month plan for Maria's bakery: a loaf post, a review that needs permission, and a question about which week to keep">
</picture>

The business in these pictures is invented. The numbers are demo data, not a customer.

## Quick start

1. [Connect Otto](https://ottowebmaster.com/mcp). It takes about a minute.
2. Paste the first prompt. You don't need the skills installed for that.
3. Say the next thing when you want it:

1. *"what gets comments and shares"*
2. *"a month of posts in my voice"*
3. *"reply to my comments"*

## Install the skills

**Claude Code**

```
/plugin marketplace add ottowebmaster/otto-facebook-page-pack
/plugin install otto-facebook-page-pack@otto-facebook-page-pack
```

**Claude.ai or the Claude desktop app:** download the skill zips from the [latest release](https://github.com/ottowebmaster/otto-facebook-page-pack/releases/latest), then go to Settings → Capabilities → Skills → Upload, one zip per skill.

## The skills

| Skill | What it does | Ask Claude |
| --- | --- | --- |
| `content-scorecard` | Audit your recent posts (by default the last 30 days, or a longer range or post count you choose) on the Otto-connected platforms in scope (Instagram, Facebook, LinkedIn, YouTube), judged against your own median, to find which traits earn their keep and which are dead weight, ending in stop/keep/test lists, the next five posts, and an updated brand/winners.md. | *"audit my content"* |
| `content-pillars` | Builds 3-5 content pillars from evidence in your Otto data (Search Console queries, Business Profile searches, comments, your best posts per platform) and your offer, each with its share of output, the formats that work for it, and 10 seed ideas. | *"what topics should I stick to"* |
| `posting-plan` | Builds a 2-4 week posting plan from your content pillars, your own winning posts and your best posting times, checks what's already scheduled in Otto, includes recurring series, and after you approve hands posts to Otto scheduling (if your connection has it), to `post-queue`, or to you to post by hand. | *"plan my content"* |
| `caption-writer` | Writes the caption, an optional call to action matched to the post's goal, alt text and 3-5 hashtags, learning from which of your own past captions performed (views, reach, search clicks) and using keywords from your real search data in Otto, in your own caption template if you have one. | *"write a caption"* |
| `social-proof-finder` | Find the proof you already have (Google reviews, positive comments on Instagram and Facebook, testimonials on your own site, DMs and emails you share) through the Otto MCP, match each piece to the claim it supports, check permission, and save a reusable proof bank. | *"find testimonials"* |
| `comment-to-lead` | Read the comments on your recent Instagram, Facebook and LinkedIn posts through the Otto MCP, sort them (keyword requests, questions, support, spam), draft public replies, send approved replies through Otto when your connection has reply tools, and write a DM flow (keyword triggers, first DM, replies once they answer) ready to load into an official Meta-approved DM tool such as ManyChat, since Otto doesn't send DMs. | *"check my comments"* |
| `weekly-social-review` | Weekly social media performance review across the platforms you choose (Instagram, Facebook, LinkedIn, YouTube), measured against your own baseline, ending in a short keep/change/test/stop plan for next week. | *"the weekly review"* |

## Also in the box

| Skill | What it does | Ask Claude |
| --- | --- | --- |
| `brand-brain` | Build and keep a plain `brand/` folder (settings, voice, audience, offer, facts, winners) that every Otto content skill reads, seeded from your real Instagram numbers, comments and website copy pulled through the Otto MCP, and updated when you wrap up a session. Works with a folder (Claude Code, Cowork, desktop) or without one (claude.ai, ChatGPT) via downloadable files and a short brand card. | *"set up my brand"* |
| `otto-start` | Gets a new Otto user from "signed up" to a first useful answer. Checks which accounts are connected through the Otto MCP, gives a connect link for each missing one, fixes the common dead ends (signed in but no Page or channel picked, a personal Instagram account, several accounts), then shows the last 7 days in 5 lines against the user's own usual and points to the right next pack. Read-only. | *"set up Otto"* |



## The prompts

6 prompts. The full text is in [PROMPTS.md](PROMPTS.md). Paste the first one before the rest.

| Prompt | What you get |
| --- | --- |
| 1. Page review: what gets comments and shares | what to post more of, what to stop, and one post for this week. |
| 2. A month of posts in my voice | 12 posts, about three a week, as a table you can approve. |
| 3. Reply to my comments | draft replies. Nothing is sent. |
| 4. Turn my Google reviews into posts | five posts from reviews, and which names need a yes first. |
| 5. An event or offer post | the post, a day-before reminder, and a cover line. |
| 6. Connect my Instagram too | whether this Page's Instagram can connect, and the one fix if it can't. |

Don't see your Instagram in Otto? The three-step fix is in the [Start Here pack's FAQ](https://github.com/ottowebmaster/otto-start-here-pack#faq).

## Good to know

- **Read-only by default.** A post, a reply, a schedule or an ad change is shown first and waits for a yes.
- **What needs Otto Pro:** Otto Pro can publish the posts you approved. Until then, you copy them onto the Page yourself.
- **Your numbers.** Comparisons use your own posts and your own recent weeks. A thin account is described as thin.
- **Visuals are made in code** from your photos and posts. No generated faces.

## FAQ

<details>
<summary><b>Do I need an Otto account?</b></summary>

Yes. The Page review reads the Page you connected. If comments can't be read, the reply prompt stops. Connecting Otto and reading your accounts is free on every plan.
</details>

<details>
<summary><b>Will it publish the month of posts?</b></summary>

No. You get a table. Otto Pro can publish the rows you approve.
</details>

<details>
<summary><b>Can it use a customer's review?</b></summary>

It drafts the post and tells you which names need a yes before you use them.
</details>

<details>
<summary><b>I manage two Pages.</b></summary>

The prompt asks which Page before any numbers.
</details>

<details>
<summary><b>What can Otto see on my Facebook Page?</b></summary>

Only the Page you connected and picked: your posts with their views and comments, where Facebook returns them. Google reviews are read only if your Business Profile is connected too.
</details>

<details>
<summary><b>My Page is quiet. Will it still work?</b></summary>

Yes. When there are too few posts to judge a single post, it judges by post type. With no past posts, it writes from a one-line description of your business.
</details>

<details>
<summary><b>Can I add my Instagram too?</b></summary>

Prompt 6 checks whether the Instagram account linked to this Page can connect. It has to be a Business or Creator account linked to the Page; if it isn't, you get the steps and the link.
</details>

<details>
<summary><b>Will it reply to comments for me?</b></summary>

It drafts replies to questions and to people who might buy, and sends nothing. Replying through Otto is Otto Pro; on other plans you copy the replies yourself.
</details>

<details>
<summary><b>Is the Facebook Page pack free?</b></summary>

Yes. The prompts and skills are free and MIT licensed, and connecting Otto and reading your accounts is free on every plan. Posting, scheduling, comment auto-replies, the Otto app, and changing an ad, a budget or an audience through Otto are Otto Pro.
</details>

<details>
<summary><b>Does it work with a personal Facebook profile?</b></summary>

No. Otto reads Facebook Pages, not personal profiles. If you don't have a Page yet, create one for the business in Facebook first, then connect it.
</details>

<details>
<summary><b>Is there a limit on Otto's free plan?</b></summary>

Yes. Without a paid Otto plan, Otto answers up to 25 data reads per workspace in any 24 hours. Checking what's connected doesn't count, and one prompt can use several reads. When they're used up, Otto says so, and reads come back as the 24 hours pass. Paid Otto plans raise or remove the limit.
</details>

<details>
<summary><b>Which Claude plan do I need?</b></summary>

Any plan, including Free. Claude lets Free, Pro, Max, Team and Enterprise accounts upload skills and add a custom connector such as Otto. Skills need code execution switched on in Claude's settings. The Free plan allows one custom connector, and Otto can be that one. On Team and Enterprise, an owner adds the connector for the organization first.
</details>

<details>
<summary><b>Does it work in ChatGPT, and do I need Claude Code?</b></summary>

The prompts work in Claude or ChatGPT with Otto connected, with nothing to install. The skills are for Claude, and you don't need Claude Code: in claude.ai or the desktop app, download the skill zips from the latest release and upload each one in Settings, Capabilities, Skills. In Claude Code, the two install commands above add the whole pack.
</details>

## License

MIT. Made by [Otto Webmaster](https://ottowebmaster.com). More packs and skills: every public Otto repo is at [github.com/ottowebmaster](https://github.com/ottowebmaster).
