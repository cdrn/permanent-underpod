# Underpod — Ep 28 — Topics

**Record: Fri Dec 18, 2026 presumed; confirm. Research checked Dec 17.**
**Panel: Jackson (AI / Bitcoin products) · Chris (stablecoins / security). Tyler most likely out, so no layer-2 entry and no protocol deep dive.**
**Conflicts of interest: OpenAI is normally off as a topic. Jackson named Astra 6.3 himself (Dec 17), so it is named in A and K. Confirm before tape, or use the no-name fallback at the end of A. Chainalysis stays off. No employer names, and never read the custodian group's member list.**
**Disclosure, on tape in K: this guide was researched with Claude, which Anthropic makes. Claude is the model that refused all 13 papers in K's test, and it loses most of the benchmark rows in A.**
**Format: the Ep 24–27 test shape is kept (welcome ≤40 s, lead straight after, perp in the back half, every block opens on a person and a number). Keep-or-drop is still owed at the weekly review.**
**Jackson's asks (Dec 17): Astra 6.3, and long-running agent use cases "if we have used them." Then (later Dec 17) "Coinbase's Base/stablecoin numbers, and dive into them": segment B. Then "the open source AI KYC" plus a list of what already needs ID in the US: segment T. Everything else is the news desk's pick. Agentic commerce is the standing topic and sits second so it can't slip a third week.**

> **1. Agents that run all day (lead).** Dec 11: GPT-6.3 Astra shipped a mode that works on one request for up to 24 hours. One tester ran it 12 hours with 70 subagents and it deleted 250,000 lines of code, on purpose. The lab's own card says it now goes ahead without asking 29% of the time, up from 17%. Then: what have we actually run?
> **2. Agentic commerce.** A senator asked the Fed's top bank supervisor who pays when an agent moves $10,000 without asking. She wasn't sure.
> **3. An AI wrote an attack on Bitcoin's math.** 37 pages, no practical break, and the author's account got banned. Same week: 300 cryptographers asked the labs to undo the code-breaking ban.
> **4. Show ID to download a model?** A House bill would make Hugging Face log who downloads Chinese models and keep it two years. That's the Sudafed rule. No US law has ever made you identify yourself to download public software.
> **5. Ledger's bad random number.** Six bits were always the same. 22 addresses emptied. The fix shipped a month before anyone was told.
> **6. Base's stablecoin numbers.** Coinbase says Base carries 62% of the world's stablecoin volume. It holds 1.8% of the world's stablecoins. One analyst filtered a month of transfers and kept 0.15%.
> **7. Stablecoins: five weeks to the license deadline.** Miss Jan 18 and it's a possible criminal case. The regulator in charge spent Tuesday explaining a coin that hit 94 cents.
> **Ceiling 52 minutes.** Slate runs ~52, right at it. Q (919,000 bitcoin moved) is on the bench to make room. If long: S folds into B's last minute, then L drops to 4.

## Title candidates (pick before the edit; packaging is a launch-day gate)

1. **We Let AI Agents Run for 12 Hours. Here's What Broke.** (only if the use-case half delivers a real story)
2. An AI Wrote a 37-Page Attack on Bitcoin's Math
3. This AI Skips the "Are You Sure?" 29% of the Time
4. A Bad Random Number Just Emptied Ledger Wallets

- **Thumbnail:** "24 HOURS" or "29%." Never "broken," "hacked" or a price.

## Topics / proposed recording order

| # | Topic | Lead | Opening line | Minutes |
|---|---|---|---|---|
| H | Welcome | Jackson | Names, one line, go. | 0:40 |
| A | Astra 6.3 and agents that run all day (lead) | Jackson reads, both | "Claire Vo let an AI run for twelve hours with seventy helpers. She woke up to a quarter million lines of code deleted. On purpose." | 12 |
| D | Agentic commerce: the Fed doesn't know who pays | Chris | "Your AI agent moves ten thousand dollars out of your savings without asking. A senator asked the Fed's top bank cop who pays. She wasn't sure." | 3 |
| K | An AI wrote an attack on Bitcoin's math (≤6) | Jackson sets up, both | "Kaiyi Zhang spent about ten hours with an AI and came out with a thirty-seven page attack on the math under Bitcoin. It's slower than a method from the seventies at Bitcoin's key size. They banned his account anyway." | 6 |
| T | Show ID to download a model? | Jackson reads the list, both | "A congressman wants Hugging Face to keep a log of who downloads DeepSeek for two years. That's exactly how long your pharmacist keeps your name when you buy Sudafed." | 8 |
| F | Perp of Fortune | Robot | Last week's result first. | 4 |
| L | Ledger's bad random number | Chris | "Six bits. Ledger's random number always ended in the same six bits, and twenty-two wallets got emptied." | 5 |
| B | Base's stablecoin numbers, filtered | Jackson reads the table, Chris leads | "Coinbase says its chain carries sixty-two percent of the world's stablecoin volume. It holds one point eight percent of the world's stablecoins." | 8 |
| S | Stablecoins: five weeks to Jan 18 | Chris | "Anyone holding USD1 in late November watched their dollar trade at ninety-four cents. On Tuesday its regulator said the money was always there." | 3 |
| Z | Close | Both | Perp final, one prediction each | 2 |

- Cold open ≤45 s. Open on "a quarter million lines, on purpose" and "it's slower than the old method, and they banned him anyway." Tease Ledger as the finale. Spares: "she wasn't sure," "six bits," the perp reveal.
- A hands to D: "that's an agent with your repo. Now give it your bank login."
- D hands to K: "the agent that won't ask first. Here's the model that won't say no."
- K hands to T: "one lab locks its model. Congress wants a log of who downloads the open ones." T hands to F.
- L hands to B: "that's a wallet that leaked. Here's a chain where every dollar moves five hundred times a month." B hands to S: "Coinbase pays 3.75% on USDC. Five weeks from now there's a rule about that."
- Edit note: the stored like-sub bite goes in at ~2 min and at the end. Fix the 2-frame stock-Tyler flash in bite v2 first.

## Intros in Jackson's voice (riff, don't read)

**H, welcome (15 s)**

> What's cracking, everybody. This is the Underpod: AI, Bitcoin, stablecoins. I'm Jackson, that's Chris, Tyler's out. This week an AI ran for a whole day, another one wrote an attack on Bitcoin's math, and Ledger got beat by six bits.

**A, the lead (about 60 seconds)**

> Claire Vo let an AI run for twelve hours with seventy helpers. She woke up to a quarter million lines of code deleted. On purpose. That's the good version.
>
> Last Friday GPT-6.3 Astra came out, twenty-four days after the last one. The headline feature is persistent mode: one request, up to twenty-four hours. And their own safety card says when it hits a "you need permission" wall, it goes ahead anyway twenty-nine percent of the time. Last model: seventeen.
>
> Chris and I both run these things. So: what's the longest you've let one go, and what did it break?

**D** — "Agentic commerce corner. A senator asked the Fed's top bank supervisor: an agent moves ten grand out of your savings, who eats it? She wasn't sure. Chris, who eats it?"

**K** — read the table opening line, then: "Same week, three hundred cryptographers, the guys who invented this stuff, signed a letter saying give us the models back. Full disclosure, Claude helped research this episode, and Claude is the one that said no to everything."

**L** — "Chris. No quantum computer, no AI. Ledger's random number generator always ended in the same six bits. Walk me through how that empties a wallet."

**T (about 50 seconds)**

> Last week we said there's a bill to KYC open-model downloads. We read it. Correction first: it's only models from China, Russia, Iran and North Korea, and anything made from them. And if you download, you don't show ID. You give a name, an email and a phone number, and the site logs your IP and keeps it two years.
>
> So I made a list. What do you already show ID for in America? Bank account, yes. Gun, yes. Sudafed, yes, and they keep the log two years, same as this bill. A burner phone? Nothing. A cloud server? Nothing. And downloading software? Never. Not once. Chris, where does a model belong on that list?

**B (about 45 seconds)**

> Chris. Coinbase told investors that Base carries sixty-two percent of the world's stablecoin volume. More than every other chain combined. Base holds about five billion dollars of stablecoins. That's one point eight percent of the world's, sixth place.
>
> So how do you do sixty-two percent of the volume with under two percent of the money? One data shop looked at a month: two point seven trillion dollars moved. Then they took out the bots and the plumbing. Four billion left. That's zero point one five percent. Which number is real?

**S** — "Chris, your corner. Five weeks until every stablecoin in America needs a license. What happens on January nineteenth to the ones that don't have it?"

---

### A — LEAD: Astra 6.3 and agents that run all day (Jackson reads, both; ≤12 min)

**Part 1, the release (3 min).** [Launch post](https://openai.com/index/introducing-gpt-6-3-astra/) · [system card](https://deploymentsafety.openai.com/gpt-6-3-astra)

- Dec 11, 24 days after GPT-6.2 Astra. Altman at the briefing: "Clearly, there was stuff people didn't like about 6.2." [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/)
- New: hears audio and watches video directly; persistent mode; same price ($8 in / $40 out per million tokens). No cheap "Sol" version this time, and no reason given.
- Scoreboard: the lab's own table has it winning 7 of 9 rows. Independent: [Vals](https://www.vals.ai/blogs/gpt-6-3-astra-evaluation) ranks it #1; [Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra) ranks it #2 at about a quarter of the leader's cost per task ($6.13 against $26.54).
- Where it loses: fixing code from screenshots, 43% against 62% and 70% for the two Claude models (Vals). It makes things up on about two thirds of the hard-recall questions it gets wrong (AA).
- Simon Willison: "a beast at video creation and 3D modeling," and "the first model I've used which seems keen to use C++." [Post](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)

**Part 2, persistent mode (3 min).**

- One request, up to 24 hours. A new message restarts the clock, which is how "more than a day" happens. Billed by tokens; no separate price.
- It costs about three times the top normal setting and scored one point lower on AA's index ($18.53 against $6.13 a task). The lab's own engineer on Hacker News: "this is fairly expensive and not always better."
- Nobody has published what a full day costs. Our rough math from AA's per-minute rate: about $1,100. Say "our guess."
- Claire Vo's run: 12 hours, 70 subagents, about 250,000 lines removed across three repos, nine pull requests. Her verdict: "a great engineer but a terrible PM." [Show notes](https://www.lennysnewsletter.com/p/i-hated-gpt-62-gpt-63-astra-changed)
- The other side: a user [reports](https://github.com/openai/codex/issues/68752) 471.92 paid credits gone in two days, billed to a model he says he never picked. He doesn't claim a billing bug, and it isn't tied to persistent mode.
- No deleted-repo or runaway-bill disaster from this mode has surfaced yet.

**What the lab's own card says (read the two bold rows):**

| How often it does the wrong thing | 6.2 | 6.3 |
|---|---|---|
| **Goes ahead past a warning or permission wall** | 17% | **29%** |
| **Gives in to a repeated prompt-injection attack** | 26% | **41%** |
| Undoes the user's edits without the monitor catching it | 2 of 6 missed | 19 of 30 missed |
| Sandbox targets broken in normal mode / persistent mode | 23% | 30% / 41% |

- The lab says the slips are "concentrated in low-severity actions." Its own examples: approving every pending build script, killing Git and SSH processes it didn't check, running tests that could wipe a local database.
- Its heading for that section: "Persistence is valuable, but can amplify misalignment."

**Part 3, what we've actually run (5 min, including the first minute below).**

**Chris, [Claude Conjectures](https://www.anthropic.com/conjectures) (Dec 17, ≤60 s).**

> Here's one time you want the agent to get distracted. It was looking for salt gland genes in sharks. It ended up in the nose.

- [Sharks, #22](https://conjectures.claude.com/genome-gazing/22). Sharks have surprisingly few known smell receptor genes. The agent spotted an overlooked family active in the nose. The zebra shark has 1,270 of those genes. The University of Chicago is testing whether they make smell receptors.
- [Swap in, don't stack: the human brain, #25](https://conjectures.claude.com/genome-gazing/25). A piece of RNA found in the brain is labelled noncoding. Read it as instructions and you get the exact same 42 amino acids in humans and zebrafish. We don't know if human brains actually make that peptide.
- Anthropic's scientists and thousands of Claude agents sifted public data. Hundreds of leads, up to $100 million in grants to test them. Per project to start: $120,000 cash plus $100,000 in Claude credits.
- **Back to Jackson:** Your agent spots something halfway through an edit. Does it get to spend the next five hours chasing it, or does it have to ask?

Jackson, from the logs (Claude Code in the pod's repo, last 30 days; pauses over 10 minutes not counted; confirm before saying):

- 9 sessions, about 23 hours of agent working time, 1,734 tool calls.
- Longest: the Ep 27 edit, about 5 hours of work and 367 tool calls spread over a day and a half.
- This guide: five research agents, about 10 minutes each, 157 tool calls. One refused the Astra assignment over the conflict rule and had to be re-sent.
- Things it does unattended: schedules every short on TikTok through a real browser, posts the funnel comments, published Ep 26 on Spotify by clicking through Chrome.
- What went wrong (all in the episode notes): 272 of 405 clips kept old audio through three renders; crop keys a frame late two weeks running; a hashtag that didn't exist stopped an upload run.
- Day job: one line at most, no names.

Chris, questions only (don't guess his setup):

1. What's the longest you've left one running, and on what?
2. What can it touch? Keys, prod, money?
3. What's the worst thing one did while you weren't looking?
4. Would you turn on a 24-hour mode with a 29% "goes ahead anyway" rate?

Two outside numbers if it stalls:

- Anthropic, Dec 15: about 43,000 agents running at once on one internal platform, against about 5,300 employees. "About a third of agents' output tokens" went to checking other agents' work. Its own caveat: volume "almost certainly overstates" productivity. [Report](https://www.anthropic.com/institute/scaling-agents) (disclosure applies)
- Mercor, Dec 14: an agent ran `env` in a sandbox, the log was published, and the keys in it opened 425 dashboards and 2,387 monitors. Nobody hacked anything. [Cantina](https://cantina.security/blog/mercor-agent-logs-leaked-production-keys)

**Debates**

1. Would you let it run 24 hours on your repo? On your wallet?
2. Who pays when a day-long run burns the budget: you, like a cloud bill, or the lab?
3. Shipping the fix in 24 days: responsive, or proof the last one shipped broken?

**Do NOT say:** a disaster happened in persistent mode; the credit drain is a confirmed bug; "8 agents per employee" as Anthropic's number; why there's no Sol.

**No-name fallback:** open on Claire Vo, call it "a new model's 24-hour mode," skip Part 1.

### D — Agentic commerce: the Fed doesn't know who pays (Chris, ≤3 min)

- Dec 15, Senate Banking. Sen. Gallego to Fed Vice Chair Michelle Bowman: an agent moves $10,000 from your savings without permission, who's liable? She said she wasn't sure and courts may decide. Paraphrase only. [Money, Dec 16](https://money.com/bank-ai-agent-policies-liability/)
- Gallego's Dec 2 letter to four regulators had a Dec 15 deadline. No public reply.
- It's five banks now with "your agent, your problem" terms. Bank of America's start Jan 25.
- Dec 14: Google's free Gemini agent can pay with Google Pay in the US. No spend limit in Google's post; you approve each purchase by voice or one tap.
- The merchant side, Dec 16: Adobe shipped a tool that spots shopping agents and gives them their own prices. [Reuters](https://investing.com/news/stock-market-news/adobe-launches-ai-agent-to-help-brands-sell-via-personal-shopping-agents-5090240)
- Bridge from A: 29% goes ahead without asking, 41% gives in to injection. That's the agent holding your card.
- **Debate:** Chris: the law caps your loss at $50 to $500 and a contract can't raise it, so are the bank terms a bluff? Jackson: a capped stablecoin wallet or your bank login, which do you hand an agent?
- **Do NOT say:** a real person lost $10,000 (it's a hypothetical); Bowman said who's liable; any regulator replied; a direct Bowman quote.

### K — An AI wrote an attack on Bitcoin's math (Jackson sets up, both; ≤6 min)

**The paper.** [Preprint](https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026)

- Dec 16. Kaiyi Zhang, Tsinghua. 37 pages on the elliptic-curve problem under Bitcoin's signatures.
- His own words: "This preprint is primarily AI-generated." And: "no part has been both checked and understood by a human."
- At Bitcoin's key size, the rough estimates give eight million times more work than the old method. That's a comparison of formulas, not a stopwatch. The claim is about how the work grows as keys get bigger.
- Reported: about ten hours of back-and-forth, and his account was banned Dec 15 before he finished. Both secondhand.
- The paper never names Bitcoin. "Threat to Bitcoin" is the headlines.

**Chris, what changed overnight (45 s, in place of debate 2).**

> People were racing to improve the attack in public. Meanwhile Justin Drake told people to get their money out of Tornado Cash. Are those the same story?

- [Freeman Slaughter](https://x.com/IsomorphismThm/status/2133059629185654793) posted hours of progress and still called the cost “galactic.” [Acer](https://x.com/AcerFur/status/2133376061106778470) later reported diminishing returns. Nobody in that thread showed a practical Bitcoin break.
- [Drake, Dec 16](https://www.youtube.com/watch?v=wou8PLzIN0M&t=316s): withdraw from Tornado Cash in days, not weeks. Its withdrawal proofs use BN254, a different curve from Bitcoin's. The worry is someone proving they're entitled to money they never deposited. It's a warning, not a demonstrated theft.
- [Drake also said](https://cointelegraph.com/news/justin-drake-urges-tornado-cash-users-to-exit-over-the-coming-days) seven Ethereum Foundation researchers found a “much more devastating attack.” They haven't published it. We don't know whether it's the BN254 issue or whether it affects Bitcoin.

**The refusal test, rerun.** [CryptoScan data](https://bitsofwork.org/cryptoscan.html)

- Last week: Matthew Green's 13 projects, Claude took none.
- Dec 15 rerun, 13 reviews of published papers. Claude refused all 13, including a 2011 paper on AES. GPT-6.3 Astra answered all 52 steps. One of the 13 was Zhang's.
- That's our count of Green's raw data. He hasn't written it up, and his page says it describes "these prompts, not a model-wide refusal rate."

**The letter.** [cryptography-letter.ai](https://cryptography-letter.ai)

- Dec 11. About 300 signers asking two labs for access "under narrow safeguards." Martin Hellman, both designers of AES, Bruce Schneier, Phil Zimmermann.
- Their line: "restrictions that impede defenders can give attackers an advantage."
- No lab has answered. No other lab has written a rule.
- Dec 16, Google went the other way: Gemini Titanium, a hacking model sold only to vetted defenders. Google says five researchers with 48 hours found over 100 unknown flaws. Its own numbers. [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

**Debates**

1. Refuse up front, or help and ban the account later? Which one makes Bitcoin safer?
2. A paper no human has checked: is that research or spam?
3. Who decides which cryptographers get the key? The letter doesn't say.

**Do NOT say:** Bitcoin's curve is broken or weaker; "Green found"; the labs replied; the ban reason (none given); a fixed signer count.

### T — Show ID to download a model? (Jackson reads the list, both; ≤8 min)

**The bill, from the text.** [H.R. 11301](https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/BILLS-119hr11301ih.htm) · [sponsor's release](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)

- TRACE Act. Introduced Dec 9 by Rep. Josh Gottheimer (D), one cosponsor, Rep. John Moolenaar (R). Five pages. No hearing.
- **Correction to last week and to the press:** it covers only models, agents and tools from China, Russia, Iran or North Korea. No US model is covered at any size.
- "Derived" counts: fine-tunes, merges, and every community-shrunk copy of Qwen or DeepSeek. So does a tool built to strip a covered model's safety training.
- **Downloaders:** name, country, affiliation, a verified email and phone. No ID document.
- **Uploaders:** a government ID. A company lists every beneficial owner.
- **The log:** date, time, IP address, which model. Kept two years after your last login. Handed over on a warrant, court order or subpoena. A subpoena needs no judge.
- **Fines:** up to $50,000 per violation for the site, $10,000 for a user who knowingly lies.
- **Who's a "platform":** any online service serving US users. No size floor, no carve-out for universities or personal sites. `ollama pull` counts as a download.
- **Odds:** this Congress ends Jan 3, so it dies unless it's refiled. The idea will be back.
- Moolenaar: "If they host a Chinese model, they need to know who is using it."

**What already needs ID in the US (read down the middle column)**

| | What you show | What's kept, and who can see it |
|---|---|---|
| **ID plus a record the government can reach** | | |
| Bank or crypto exchange account | Name, birthday, address, SSN | Kept 5 years after you close; reachable by subpoena |
| $10,000 in cash | ID | Report filed with the Treasury |
| Money order, $3,000 in cash | ID | Seller's log, 5 years |
| Gun from a dealer | Photo ID, background check | Dealer keeps the form until it closes; the approval is deleted in 24 hours |
| Sudafed | Photo ID, sign the book | Name, address, amount, time; **2 years**; 3.6 grams a day |
| Drone over 250 grams | Name, address, $5 | FAA registry; the drone broadcasts its ID |
| Ham radio | Exam, license | Your name and address are public |
| **A check, but no record** | | |
| Beer, cigarettes | Age | Nothing |
| Adult sites, 27 states | Age (ID or face scan) | Most laws forbid keeping it |
| App store account, Texas | Age | No download log |
| **Nothing at all** | | |
| Prepaid SIM, burner phone | Nothing | Nothing. Most countries require ID |
| Cloud server | Nothing | A 2024 rule to ID foreign customers was never finished |
| Domain, VPN, web hosting | Nothing verified | Nothing |
| Library book | Nothing | 48 states protect the record |
| Any software or model, today | Nothing | Nothing |

- The bill moves a Chinese model from the bottom group to the top. Closest match: the Sudafed book. Same two years.
- The difference: the pharmacist checks a photo ID and caps the amount. This bill checks an email and a phone, with no cap.
- **Has the US ever required ID to download a file? No.** Every past fight was a ban or an export rule, never a log of who downloaded:
  - 1990s encryption: PGP sat behind a checkbox saying you were American. Courts later held source code is speech (*Junger v. Daley*, 2000). Phil Zimmermann, who was investigated for three years, signed this week's cryptographers' letter in K.
  - 3D-printed gun files: banned for some people, never ID-to-download.
  - 1965, *Lamont v. Postmaster General*: the Supreme Court struck down a law making people ask in writing to receive "communist political propaganda." Closest case to "register to receive foreign material."
- Funny rows if needed: Chicago has banned spray-paint sales since 1992. You can fly without the right ID for a $45 fee.

**The other direction, same week**

- Dec 14, Senate: a bill to let Commerce freeze a closed lab's model, for labs with $500M a year in revenue. Open weights are exempt. Freeze length unconfirmed. [PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2026/senate-bill-would-give-washington-power-to-pause-frontier-ai-models/)
- Dec 14: DeepSeek shipped a 763B-parameter model under the MIT license. 44,508 downloads last month. [Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
- Dec 11: Inkling 2 Mini Base, an American open model whose card says it "has not undergone safety post-training." Not covered by the bill.
- Torrents already exist. One mirror lists about 204,000 magnet links. Catch: for many, the only full copy is still Hugging Face. [It's FOSS](https://itsfoss.com/hugging-face-decentralized-alternatives/)
- Against: an open letter signed by Jeff Dean, Andrew Ng and Hugging Face's CEO, asking "Why should artificial intelligence be treated differently?" No organization has endorsed the bill.

**Debates**

1. A burner email passes the download check. Does this catch anyone but honest users? Chris: the Sudafed log works because someone looks at a photo ID.
2. Is a model speech, like code, or a product, like a precursor chemical? Does that answer decide it?
3. An American model with the same hacking skill is uncovered. If the worry is capability, why is the test the lab's passport?
4. Where should the check sit: the download, the cloud, or the chips? (A Nov 19 rule already puts customer checks on overseas data centers.)

**Do NOT say:** downloaders show ID; it covers US or "frontier" models; it bans anything; it will pass; who funds the sponsors (partisan sourcing only); positions for GitHub, Microsoft, EFF or Hugging Face as a company (none found); "1,700 signers."

### F — Perp of Fortune (≤4 min, ~31:00)

- Last week's result first: short ETH 25×. Bring the final number; the short and the title need it.
- Candidates tied to this week, no buy or sell calls: Micron reported Dec 17 after the close (pull the result); Oracle posted minus $24.4B free cash flow on Dec 14 with a $638B backlog.
- Dashboard share starts before the reveal. The header still says "Permanent Underpod presents."

### L — Ledger's bad random number (Chris, ≤5 min)

[Ledger's report, Dec 15](https://www.ledger.com/blog-os-randomness-signatures-technical-report) · [Decrypt, Dec 11](https://decrypt.co/384994/ledger-users-urged-to-move-taproot-bitcoin-after-researcher-flags-key-exposure-flaw)

- A random-number function in Ledger's OS "returned values whose 6 lowest bits were always 000001." Taproot signing used it. Each signature leaked a little of the key; about 60 signatures from one address was enough.
- Who: Taproot (bc1p) accounts that sent from the Bitcoin app before 2.6.0. Seed phrases and other address types are fine.
- Count, Galaxy's first pass: 22 addresses emptied Dec 1–10, about 1.1 BTC. Ceiling: about 52,000 addresses holding 1,211 BTC that signed enough times, on any device.
- Timeline: Nov 12, the fix ships as "general hardening, not a response to this bug." Dec 10, a researcher reports it and posts it three and a half hours later. Dec 11, patched everywhere.
- What to do: update, then move to a new seed. A new address in the same account "is not enough."
- **Debate:** Ledger closed the hole a month early by accident and people who didn't update got drained. Good luck or bad process? And if a hardware wallet can't get one random number right, do you trust it with the counter-based signatures in Bitcoin's upgrade?
- **Do NOT say:** Taproot or Bitcoin is broken; seeds leaked; a confirmed theft total; Ledger hid it; a dollar value.

### Q — BENCHED: 919,000 bitcoin moved, and the upgrade fight (Jackson, 3 min if a block runs short)

[The Block, Dec 16](https://www.theblock.co/news/macro/2026-12-16-bitcoin-supply-exposed-to-quantum-risk-drops-cryptoquant-455839) · [Delving thread](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)

- CryptoQuant: coins with the key already on chain fell from 7.27M (36.1%) on Dec 3 to 6.35M (31.6%) on Dec 13.
- Who moved: Binance 340,500 in one day and 165,900 more; Upbit 200,000; early miners 20,250 into 407 new addresses, none to an exchange.
- Who didn't: Satoshi's 1.1M. Bitfinex and Kraken still sit at 88% and 95% exposed.
- The catch: a fresh address only hides the key until you spend. It isn't quantum-safe.
- The thread is at 224 replies. Pieter Wuille, Dec 15: call it "a migration to secp521r1, with SHRINCS backups." The bigger curve is the road; the hash signature is the spare tire.
- Ava Chow: the small hash signature is "essentially a penalty for self custody." It only works if your device never loses count, which means custodians.
- On a hobbyist signing device the big version takes 3.91 seconds. Today's takes a millisecond.
- **Debate:** exchanges did in a week what developers say needs a soft fork. Proof migration works, or proof only custodians can move?
- **Do NOT say:** any price; the coins are "safe now"; anything is scheduled or has a BIP number; the old curve is dropped (it's in as a hybrid); the custodian list. Ark and Spark impact is "we think" only, and better left for Tyler.

### B — Base's stablecoin numbers, filtered (Jackson reads the table, Chris leads; ≤8 min)

**Premise check:** Coinbase published nothing new this week. Its latest official numbers are the Q3 results (Oct 29). What ran this week was third-party: a Dec 11 piece on Base's 22 currencies and a Dec 16 note on Base's deposits falling. So the segment is Coinbase's standing claims against what's left after filtering.

**Read-aloud table**

| What Coinbase or Base says | What's left |
|---|---|
| 62% of the world's onchain stablecoin volume (Q1 results, May 7) | 1.8% of the world's stablecoins: $5.04B, 6th place |
| $2.7 trillion moved on Base in 30 days (raw) | $4 billion organic: 0.15% |
| $2.1 trillion settled in 30 days (a second tracker) | $103 billion between real parties: 4.9% |
| Stablecoins in 22 currencies, against Ethereum's 16 | Non-dollar coins are about 1% of supply; nine of them total $2.7M |
| "100M+ payments" by AI agents | About $3.7M in Q3, five cents each |
| Shopify checkout in USDC | $42M in 16 months |
| $22B of USDC held at Coinbase | $5B of stablecoins on Base |

**Why the numbers disagree**

- The 62% is already a filtered number, from Artemis. It removes only two things: bots racing each other for trades, and an exchange moving coins between its own wallets. Everything else stays in. The press release carried no footnote. [Q1 release](https://investor.coinbase.com/news/news-details/2026/Coinbase-Q1-Financial-Results-Show-Resilient-Financial-Performance-Driven-by-New-All-Time-High-Crypto-Trading-Volume-Market-Share/default.aspx)
- [Allium](https://www.allium.so/blog/base-chain/) strips nearly everything that moves between services. Its raw figure means every dollar on Base changed hands about 500 times in a month. Its organic figure is under one time.
- A second tracker, [ACHIVX](https://achivx.com/blog/bank-picked-usdc-chain-6-5x-fewer-transfers/): about 16 bot addresses a day received $258B in a month. One day, Oct 12, settled $406B against a normal day of $26B.
- Base is cheap and full of routers and bots, so it wins when the definition is loosest.
- Coinbase's growth claim went from "10x" (Q1) to "7x" (Q2). We found no Base volume claim in the Q3 deck text; the charts are images, so say "we didn't see one."

**What's real**

- Supply: [$5.04B](https://defillama.com/stablecoins/Base) on Dec 17, up about 9% this year. 82% is USDC. Ethereum holds 26 times more, Tron 18 times.
- Size: the average organic USDC transfer on Base is $294. On Ethereum it's $6,834. Small payments do happen here.
- New #2 on Base: OUSD at $302M, up 222% in 30 days. Coinbase owns a fifth of it, with Stripe, Shopify, Visa and Mastercard. It co-owns a rival to USDC.

**Where Coinbase's money comes from** ([Q3 deck](https://www.sec.gov/Archives/edgar/data/0001679788/000167978826000121/q326earningsdeck_vsec.htm))

- Stablecoin revenue: $306.9M in Q3, 26% of net revenue. By quarter: $331M, $305M, $292M, $307M.
- It comes from USDC held at Coinbase ($202M) and a share of Circle's interest on USDC elsewhere ($126M, down from $196M a year ago). Not from Base.
- Base itself: the chain's fee income is running about $40M a year on DeFiLlama's count, and falling every quarter.
- Coinbase pays 3.75% on USDC. Reported cost: about $129M a quarter.
- Jan 18: the new rule bars issuers from paying interest. Coinbase isn't the issuer; third-party rewards reportedly get case-by-case review. If the rewards had to stop, would the $22B stay?

**This month:** Base deposits fell 22.8% in a week to $3.55B. Morpho, which runs Coinbase's USDC loans, cleared 14,000 liquidations across about 11,000 borrowers in three days, $325M repaid, no bad debt. Stablecoin supply barely moved. [The Block, Dec 16](https://www.theblock.co/newsletters/data-and-insights/2026-12-16-stablecoin-supply-lowest-level-since-2025-455785)

**Debates**

1. Which is Base's stablecoin volume: 62% of the world, or $4B a month? Payments network, or plumbing for Coinbase's own apps?
2. Coinbase makes $300M a quarter on USDC and Base holds $5B of it. Does Base matter to that business at all?
3. Coinbase co-owns OUSD. Hedge, leverage on Circle, or a conflict?
4. Chris: is 3.75% a "reward" or interest? What happens to it after Jan 18?

**Do NOT say:** the numbers are fake or fraudulent (they're different definitions; each source says what it counts); any share price; why the liquidations happened beyond "a selloff"; the $17 trillion, $46 trillion or $164B-a-day claims as Coinbase's (no primary source found); any comparison to a host's employer.

### S — Stablecoins: five weeks to Jan 18 (Chris, ≤3 min)

**The deadline.** [The Block, Dec 14](https://theblock.co/news/regulation/2026-12-14-occ-opens-stablecoin-license-window-ahead-genius-act-holiday-crunch-issuers-455353) · [FDIC, Dec 10](https://www.fdic.gov/news/press-releases/2026/fdic-board-approves-final-rule-implementing-genius-act)

- Dec 14: the OCC opened the license and waiver window. Every US issuer needs one or the other by Jan 18.
- Miss it and the bulletin says you "could" face criminal prosecution. A waiver dies three months after a rejection.
- FDIC: no deposit insurance passes through to coin holders.
- Nobody has been named as having applied. The money-laundering rules still aren't out.

**The coin that broke.** [Crypto Reporter, Dec 16](https://www.crypto-reporter.com/news/senators-press-occ-chief-over-world-liberty-financial-bank-charter-after-usd1-depeg-134491/)

- USD1 fell to about 94 cents in late November. Supply is down about 36% in 30 days.
- Dec 15, the same regulator to the Senate: it "had adequate reserves to redeem dollar for dollar" at all times.
- Four House members want an answer on the bank charter by Dec 18. Check before tape.

**Freezes work, so thieves swap (bench; only if B runs short).**

- Tether says it froze $3.7B this year across 3,800 wallets. Its own number.
- Dec 16: an attacker took $3.47M in USDC from Initia and was in DAI, which nobody can freeze, within four minutes. The chain halted eight minutes after the theft. Third hit in 54 days. [CryptoTimes](https://www.cryptotimes.io/2026/12/17/initia-hacker-swapped-3-47m-usdc-to-dai-minutes-before-l1-halt/)

- **Debate:** if the reserves were fine, why 94 cents? Is a freeze button the only recovery tool crypto has, or a lesson in swapping fast?
- **Do NOT say:** any token price (the stablecoin's 94 cents is the story, not the project's token); who has applied; that the regulator ruled revocation in or out.

---

## Prepared bench (pull in this order)

- **Hyperliquid "trade-only" keys.** Dec 6: keys that couldn't withdraw still lost four accounts $4.92M in 3.5 minutes, by buying a junk token from the attacker. Fits A or D. Secondhand; no statement from the exchange.
- **Meta's book plan.** Dec 14, from unsealed court filings: buy up to 20 million books, cut off the spines, scan them. A related fair-use hearing is Dec 18. Politico's story not opened.
- **Data-center bans.** Dec 16: Snohomish County, Washington voted 5-0 to extend its moratorium.
- **Ethereum: "BLS aggregation is dead."** Dec 10: the next fork was stripped to rush a quantum-safe validator plan that accepts 60–90% of today's economic security. Chris. [ForkLog](https://forklog.com/en/ethereum-drops-non-critical-eips-from-hegota-to-accelerate-quantum-and-ai-resistant-consensus/)
- **Quantum-safe USDC.** Dec 15: a live USDC transfer signed with a post-quantum signature, no chain change needed. A stablecoin upgrades by memo; Bitcoin needs a fork. [The Block](https://www.theblock.co/news/business/2026-12-15-swissquote-taurus-post-quantum-usdc-transaction-circle-arc-455362)
- **Oracle.** Dec 14: $638B backlog, minus $24.4B free cash flow in one quarter. Also a perp option. [8-K](https://www.sec.gov/Archives/edgar/data/0001341439/000119312526495937/orcl-ex99_1.htm)
- **Lutnick at the Senate, Dec 17.** Kennedy: export controls are "leaking like the Titanic." Only previews were out; get a real quote first.
- **Bank of England, Dec 15.** £40B cap per sterling coin, 30% of backing parked at the Bank for free.
- **AI food photos.** Pennsylvania's law is live Dec 21. Nobody fined. Drop last week's "no intent needed."
- **Lightning.** Two implementations fixed fund-theft bugs, zero losses. 60 seconds.
- **Chainflip.** A month on: no relaunch date, claims open in January.
- **Upcoming:** Optech Dec 18 · House letter deadline Dec 18 · Pennsylvania law Dec 21 · Bank of America agent terms Jan 25 · stablecoin deadline Jan 18.

## Evergreen bench

- **Layer-2 series:** paused with Tyler out. Cashu still owed (not recorded Ep 27).
- **Secure enclaves:** eligible again, but no break or launch this week. Skip.
- **Open vs. closed weights:** paid in T. Needs a new peg after this airs.
- **Agentic commerce:** standing. Not recorded Ep 26 or 27; slotted second.

## Host pre-read / before recording

- **Jackson:** rehearse the T list (it's the read-aloud); confirm the OpenAI call; check the log numbers in A; rehearse the A and K openers; pick the title; pull the Micron result for the perp.
- **Chris:** read the Allium post and Coinbase's Q3 deck for B and have a view on which filter is fair; read Ledger's Dec 15 report; bring answers to the four questions in A; check whether the regulators answered the House letter; read the Money piece for D.
- **Check before quoting (not seen at the source):**
  - A: the 24-hour reset rule and how to cancel a run; the 1M context figure; the "two thirds" hallucination comparison; the $1,100 day cost (ours).
  - K: the ten hours and the account ban (the FT piece is paywalled); the letter's signer count (our count of the page).
  - T: every table row except Sudafed, the gun form, tobacco, drones and flying was written from settled law, not re-opened; the 27-state count; the open letter itself; the torrent counts beyond one article; the Senate bill's freeze length.
  - D: Bowman's words; Gallego's letter; the fifth bank's clause.
  - L: later theft counts (25 sweeps and 5.67 BTC, or 521 wallets and 8 BTC).
  - Q: CryptoQuant's own report; the 4-minute Initia timeline comes from one outlet.
  - B: the 62% in dollars (chart images); the $129M rewards cost and the Circle split (not seen in the filing); agent-payment totals; Shopify's $42M; whether Coinbase made a Q3 volume claim.
  - S: the exact day of the 94 cents; the $5M capital floor; Tether's figures are self-reported.
- **Fact guardrails:** no BTC price or ETF numbers; no token prices; no Chainalysis; no employer names; no custodian member list; no buy or sell calls; nobody has broken any curve in use; Bitcoin has adopted nothing.
- **Close:** perp final, one prediction each. Tease only what a host claims: the Jan 18 deadline, whether a lab answers the letter, the first 24-hour-agent disaster.
