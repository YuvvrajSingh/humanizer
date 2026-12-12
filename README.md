# Humanizer

A fork of [blader/humanizer](https://github.com/blader/humanizer) that removes AI writing patterns and sharpens prose with five clarity-first writing principles, without changing what the text says. Built on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), it works in Claude Code, Codex, Cursor, and any other agent that supports skills.

**Before:**
> I'm thrilled to announce that shared drafts are finally here! 🚀 For months, our own team was drowning in files named final_v7.docx — and we knew there had to be a better way. Now two people can edit the same doc at once, with every change appearing live for both of them. It's not just a feature; it's a whole new way to collaborate. Comments stay anchored to the exact sentence they reference, even as the text around them evolves. And the best part? It's available today on every plan, completely free. Let that sink in.

**After:**
> Shared drafts are out today. For months our own team passed around files named final_v7.docx, and we needed a better way. Now two people can edit the same doc at once and see each other's changes as they type. Comments stay attached to the sentence they're about, even when the text around it changes. It's free on every plan.

In an upstream blind test on `blader/humanizer`, judges preferred Humanizer's rewrite over the original AI text 16 times out of 16 ([upstream #229](https://github.com/blader/humanizer/issues/229)).

Humanizer edits for human readers. It does not try to get past AI detectors, and detectors still flag most of its output.

## Writing principles in this fork

Beyond removing the 26 AI tells, this fork applies five writing principles whenever text is a rewrite target or you ask to tighten it, ranked strictly below factual fidelity and your voice:

1. **Writing is thinking.** If simplifying a sentence exposes fuzzy logic or forces a choice between two meanings, Humanizer flags it for you instead of papering over it with filler.
2. **Cut every unnecessary word.** Every kept sentence must earn its place. Filler, corporate jargon, and fancy words used to sound smart are pruned.
3. **Write to build relationships.** In essays, newsletters, and personal posts, keep your stated interests and opinions and cut hype, fake urgency, and manipulative pressure, while respecting honest intent.
4. **Say something true in an interesting way.** Pack the most concrete claims into the fewest sentences. Short, dense lines stay when they make a specific, falsifiable claim; hollow aphorisms are cut.
5. **Simplicity, active voice, and optional curiosity loops.** Prefer short, clear arguments, put the subject first with strong action verbs when the actor is known (never inventing one), and in essays, posts, or headlines, move a real question or tension from the draft to the opening when it fits. Replies, reference docs, instructions, and legal prose stay answer-first.

## The five strongest tells

These are the most common signs of AI writing, and Humanizer rewrites any of them on sight:

1. **Not X but Y:** "It's not just a feature, it's a shift."
2. **One-line closers:** "Let that sink in."
3. **Sayings that sound deep:** "At its core, what really matters is..."
4. **A staged run-up:** "Here's the thing." "Honestly?" "The hard part is..."
5. **Arguing with no one:** "I'm not saying X, but..."

Humanizer checks for [26 patterns](#the-26-patterns) in all.

## Installation

Once installed, run it with `/humanizer`.

> **Note:** This fork uses the same skill name (`humanizer`) as upstream `blader/humanizer`. Installing both at the same time causes one to shadow the other; uninstall upstream first if you want this fork active.

### Claude Code

```text
/plugin marketplace add YuvvrajSingh/humanizer
/plugin install humanizer@humanizer
```

The plugin requires Claude Code 2.1.142 or newer; on older versions, run `npx skills add YuvvrajSingh/humanizer --global --agent claude-code`.

### Codex

```bash
npx skills add YuvvrajSingh/humanizer --global --agent codex
```

### pi

```bash
pi install git:github.com/YuvvrajSingh/humanizer
```

Add `-l` to install it only in the current project. `pi update --extensions` pulls new versions.

### Claude.ai and Claude Desktop

Download this repository as a ZIP (**Code → Download ZIP**) and upload it as a skill in Settings.

### Other agents

```bash
npx skills add YuvvrajSingh/humanizer --global --agent '*'
```

This installs Humanizer for every agent the Skills CLI supports, including Cursor, Gemini CLI, GitHub Copilot, and Windsurf. Omit `--global` in any command above to install it only in the current project. For an agent the Skills CLI does not cover, copy `SKILL.md` into its skill folder.

## Usage

Call the skill directly:

```
/humanizer

[paste your text here]
```

Or ask in plain language:

```
Please humanize this text: [your text]
```

To rewrite a file, pass its path:

```
Humanize the prose in docs/launch-post.md
```

Humanizer reads the current file in full before editing, including files it wrote earlier in the session. Its summary states how many sections it reviewed and names any it could not cover.

### Match your voice

To make the rewrite sound like you, include a writing sample:

```
/humanizer

Here's a sample of my writing for voice matching:
[paste 2-3 paragraphs of your own writing]

Now humanize this text:
[paste AI text to humanize]
```

Humanizer follows the sample's rhythm, word choice, punctuation, and deliberate quirks, including dashes if you use them.

## How it works

A language model writes whatever is most likely to come next, so by default it makes the choice that fits the widest range of readers and subjects. A person chooses for one reader and one subject. Every tell Humanizer looks for is a form of that default choice: a sentence that signals importance instead of adding a fact, rhythm or formatting applied by rule, an ordinary fact dressed as a pivotal one, text left over from the chat, or a reply that re-explains what the reader already knows.

> "LLMs use statistical algorithms to guess what should come next. The result tends toward the most statistically likely result that applies to the widest variety of cases."
> Wikipedia, ["Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)

Humanizer marks every tell and unclear claim it finds, strongest first. It drafts a rewrite, cutting filler and merging, splitting, or reordering sentences and paragraphs as needed, then checks the draft against the patterns and the original claims before writing the final version. It keeps every supported claim and never invents facts, actors, opinions, or reactions.

When you paste text, Humanizer shows its work: the first rewrite, a short list of surviving tells (plus any unclear or ambiguous claims), and the final version. Point it at a file and it edits only the prose, leaving code, data, frontmatter, and link targets alone, and reports any unclear claims separately instead of inserting notes into the file. In embedded mode, it returns only the final text. Personal writing keeps the writer's opinions and quirks; technical and reference prose stays neutral and plain. Informal human text, such as chat messages, rants, and angry reviews, is left alone unless §22 chatbot residue or two unrelated tells appear together (or you ask to tighten it), and Humanizer keeps the writer's anger at full strength.

## The 26 patterns

Humanizer numbers the patterns from strongest and most common to weakest. It edits any of the first five on one sighting, and acts on a pattern marked *weak alone* only when other tells appear in the same passage, because a careful writer may use any one of them on purpose.

### A. Staging instead of stating

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 1 | **Not X but Y** | "It's not just X, it's Y", "This doesn't mean X. It means Y." | State the point directly |
| 2 | **One-line closers and dramatic fragments** | "That is the real win." after every section; "This shows the importance of..." after an example; "No prior. No nostalgia." | Cut the closer that repeats or explains the example; merge fragments into a specific claim |
| 3 | **Sayings that sound deep** | "At its core, what matters is...", "Symmetry is the language of trust" | Replace hollow sayings with the specific claim; keep dense lines that carry a falsifiable fact |
| 4 | **Staged run-up before the point** | "Let's dive in", "Honestly? It depends...", "The hard part is...", "the part that doesn't" | Remove the run-up and state the point; name what "the part" stands for; optionally open essays/posts with a real question or tension from the draft |
| 5 | **Arguing with no one** | "This isn't mainly about...", "A tempting approach would be..." | Remove the unraised objection or fake option; keep any real claim |

### B. Rhythm by rule

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 6 | **Forced triads** | "innovation, inspiration, and insights"; three examples plus a lesson | Use the number of items the meaning needs |
| 7 | **Repeated sentence openings** | "She noted... She noted... She filed..." | Merge the sentences or change the subject |
| 8 | **Dashes as the universal connector** (*weak alone*) | "institutions—not the people—yet this continues—" | Use periods, commas, colons, or parentheses; match a sample that uses dashes |
| 9 | **Stacked qualifiers** (*weak alone*) | "could potentially possibly be argued" | Keep only qualifiers the source supports |
| 10 | **Hyphenated pairs everywhere** (*weak alone*) | "the report is high-quality" | Keep the hyphen before the noun or where the dictionary always uses one |
| 11 | **Passive voice and missing subjects** (*weak alone*) | "No configuration file needed" | Put the known actor first with a strong verb; keep passive when the actor is unknown or irrelevant |

### C. Inflation and borrowed authority

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 12 | **Overused AI words** | "delve... testament... landscape... showcasing" | Use plain words |
| 13 | **Inflated significance** | "marking a pivotal moment", "Despite challenges... continues to thrive", "The future looks bright" | Keep the fact and drop the significance; end on the last concrete fact |
| 14 | **Vague connection or association** | "associated with the leadership of", "in connection with" | Name the relationship if the draft gives it |
| 15 | **Shallow -ing phrases** | "symbolizing... reflecting... showcasing..." | Keep only what the source supports |
| 16 | **Sales language** | "nestled within the breathtaking region" | State what the thing is; keep honest product details and cut hype |
| 17 | **Borrowed authority** | "Experts believe...", "cited in NYT, BBC, FT, and The Hindu" | Name a real source from the draft, or remove the claim or list |
| 18 | **Avoiding is, are, and has** | "serves as... features... boasts... utilize" | "is... has... use" |

### D. Formatting by rule

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 19 | **Bold as decoration** | "**OKRs**, **KPIs**"; "**Performance:** Performance improved" | Remove the bold; turn a labeled list into prose |
| 20 | **Decorative headings** | "Strategic Negotiations And Partnerships", "🚀 Launch Phase:", "The decision, on one screen" | Sentence case; remove emojis and arrows; name what the section holds |
| 21 | **Curly quotation marks** (*weak alone*) | `said “the project”` | `said "the project"` |

### E. Leftovers from the chat and the draft

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 22 | **Chatbot residue** | "Great question! ... I hope this helps!" | Remove the wrapper and keep the content |
| 23 | **Knowledge-limit disclaimers and guesses** | "While details are limited in available sources, it appears..." | State what the source does not show, or cut the sentence |
| 24 | **A heading repeated in the first sentence** | "## Performance" + "Speed matters." | Let the heading do the work |
| 25 | **Writing about the document instead of its subject** | "This function was added to replace...", "compiled from...", "The table below compares..." | Describe the subject; state a convention only when the reader cannot infer it |

### F. Writing for the wrong reader

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 26 | **Re-explaining what the reader knows** | A reply that walks the diagnosis and proves the plan works before the decision | Lead with the decision; leave the diagnosis and the proof for the ticket that follows |

## Full example

**Before (AI-sounding):**
> I recently spent five unforgettable days in Lisbon last October, and let me tell you — this city completely stole my heart. From the moment I checked into my charming hotel perched high in the historic Alfama district, I knew I was somewhere truly special.
>
> Yes, the famous hills are challenging — with countless stairs between my hotel and everything else, my legs certainly felt it! — but every climb rewards you with breathtaking, panoramic views that make it all worthwhile.
>
> No trip would be complete without riding the iconic Tram 28, a roughly forty-minute journey shared with plenty of fellow travelers eager to capture the magic. And the food? Simply divine. While the pastéis de nata at Pastéis de Belém are a beloved national treasure, my absolute favorite came from a hidden gem in Graça, still warm from the oven.
>
> But what truly makes Lisbon special isn't just the sights — it's the feeling. Wander just a block or two above the main squares and you'll discover a quieter, more authentic side of the city, inviting you to slow down and savor every moment.
>
> Of course, the must-see São Jorge Castle offers stunning views over the rooftops below. The queues can be long, but the experience is absolutely worth it for any history buff or curious traveler.
>
> Would I go back? Absolutely — next time in spring, and with better shoes! Lisbon isn't just a place to visit; it's a place to fall in love with, again and again. ✨

**After:**
> I spent five days in Lisbon last October. My hotel was up in Alfama, with a lot of stairs between it and everything else. My legs felt every one of them, but the views from the top made up for it.
>
> I rode Tram 28 for about forty minutes with plenty of other tourists.
>
> The custard tarts at Pastéis de Belém are the famous ones. My favorite came from a place in Graça, still warm from the oven.
>
> A block or two above the main squares, the streets are quieter and slower. São Jorge Castle has good views over the rooftops; the queues can be long, though it is worth the wait for history buffs.
>
> I'd go back, in spring next time, and with better shoes.

## Sources

- [blader/humanizer](https://github.com/blader/humanizer) is the upstream skill this fork builds on.
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) is the source for the pattern list.
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) maintains the page.
- El Attar, Dönmez, Maurer, and Falenska, ["A Systematic Analysis of Linguistic Features in AI-Generated English Text Detection Across Domains and Models"](https://arxiv.org/abs/2606.04177) (2026) is the source for the caution that most signals change with the model and the text type.

## Version history

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT

If Humanizer helps you, a star helps other people find it.
