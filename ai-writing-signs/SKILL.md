---
name: ai-writing-signs
description: Check text for the signs of AI writing catalogued by Wikipedia, or edit a draft to remove them. Use whenever the user asks whether something sounds AI-written or like ChatGPT, wants a draft made less robotic or more human, asks to review an article, post, email, comment or edit summary for AI tells, or wants a Wikipedia draft or its citations checked for chatbot leftovers, even if they never say "AI detection".
---

# Signs of AI writing

Based on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and its Style and Markup subpages (read December 2026, CC BY-SA 4.0). Models change quickly, so re-read the page if the user needs current detail.

## Pick the job

- **Review**: report the signs found. Do not rewrite unless asked.
- **Edit**: rewrite to remove them, keeping the meaning and every fact.

If the request does not say which, review.

## Judging

No single sign proves AI wrote something. Humans use all of these. Weigh clusters, and say "shows signs of" rather than "was written by AI": a false accusation hurts a real person.

Strength of evidence:

- **Near-conclusive that a chatbot was involved:** leaked internal codes, chatbot replies pasted into the text, `utm_source=chatgpt.com` and similar. A tracking tag shows the tool found the link, not that it wrote the prose.
- **Strong:** several invented or broken citations, unfilled placeholders, many AI vocabulary words together.
- **Weak alone:** em dashes, curly quotes, Title Case, transition words, a list of three.
- **Not evidence:** perfect grammar, formal or bland prose, mixed casual and formal tone, missing citations, ordinary markup, repeated boilerplate.

Text that dates from before 30 November 2022 (ChatGPT's launch) can be ruled out. Human writing more often has plain "is" and "has", plain verbs (wrote, used, died), firm claims ("the only", "the first") and qualifiers ("very", "perhaps").

## Patterns

### Content
- Inflated significance: "a testament to", "pivotal role", "evolving landscape", "indelible mark", "setting the stage for"
- Claims the topic "has shaped discussions about" other things
- Proving notability: "independent coverage", "profiled in", listing outlet types
- Stressing that databases or records "identify" the subject, or that it "maintains an active social media presence"
- Trailing "-ing" analysis: "highlighting...", "reflecting...", "ensuring..."
- Vague links ("associated with", "connected to") instead of the actual relationship
- Vague sources ("experts argue", "industry reports"), or one source presented as many
- "Despite these challenges..." endings, "Future Outlook" and "Awards and recognition" sections

### Language
- AI vocabulary, by era:
  - 2023 to mid-2024: additionally, delve, tapestry, testament, intricate, pivotal, crucial, garner, interplay
  - Mid-2024 to mid-2025: align with, fostering, showcasing, vibrant, enduring, enhance
  - Mid-2025 to mid-2026: emphasizing, highlighting, enhance, showcasing
  - Mid-2026 on: multifaceted, leverage, practical, prioritize, quietly, steady, dependable, matters
- "Serves as", "stands as", "boasts", "features" in place of "is" and "has"
- "Not just X, but also Y", "Not X, but Y", "Y rather than X"
- Groups of three used to sound thorough
- A list or descriptive title treated as a proper noun in the opening sentence

### Style and structure
- Title Case headings; too much bold; lists with bold inline headers
- A heading repeating the title, skipped heading levels, many level 1 headings, headings holding only other headings
- Emoji as decoration; small unnecessary tables; curly quotes and apostrophes

### Chatbot text left in
- "I hope this helps", "Certainly!", "Would you like...", "You're absolutely right!"
- Source disclaimers: "not widely documented", "based on available information", "does not establish that", "should not be confused with", "treated as tradition rather than fact", "it's important to note"
- Placeholders: "[Your Name]", "2025-XX-XX", "INSERT_SOURCE_URL", example.com links
- Editing notes in HTML comments: "verify before publishing"

### Citations
- Links that were never real, or go only to a home page
- Invalid ISBNs or DOIs; valid DOIs or ISBNs that belong to a different work
- Books with no page number, or pages that do not support the claim
- References defined but unused, broken reference syntax, stray `↩`, access dates far older than the edit

Check these by opening the link or looking up the identifier. If you cannot, say it is unchecked.

### Wiki markup (Wikipedia drafts only)
- Markdown where wikitext belongs; broken templates; nonexistent categories or templates
- Words lost after colons ("Category people"); a whole article inside `<nowiki>`
- Leaked codes: `oaicite`, `contentReference`, `turn0search0`, `attributableIndex` (ChatGPT); `[cite: 1]`, `[span_1]`, `<mark>` (Gemini); `grok_card` (Grok); `【85†L261-269】` (DeepSeek); `[attached_file:1]`, `ppl-ai-file-upload` (Perplexity); `:::writing{...}`

### Talk comments, edit summaries, accounts
- Made-up or misquoted policies; pasted maintenance banners; long comments split into titled sections
- Customer-service tone; insisting on human effort; asking others to identify the problems; dismissing concerns as speculation
- Edit summaries that assure policy compliance and neutrality, list what was "preserved" or "avoided", stress reliable sources, itemize parameters or cite reviewer feedback
- "Submission statements" to reviewers, drafts pre-marked "declined", formulaic "About Me / Let's Connect" user pages
- A sudden change in someone's writing style. Rapid edits across unrelated pages matter only if permissions gaming is already suspected.

### Older signs
Promotional prose ("nestled", "in the heart of", "rich heritage"), knowledge-cutoff notes, "as an AI language model", "In conclusion" summaries, frequent em dashes, text cut off mid-thought, swapping synonyms to avoid repeating a word. Some 2026 models avoid dashes so completely that uniform commas and periods is now a sign too.

## Review output

1. One-line verdict: few, some or many signs, and how sure you are.
2. Findings, strongest first: quoted text, pattern name, why it matters.
3. What you could not check.

Quote only what is really in the text. If there is little to report, say so.

## Editing

Fix the cause, not the word. Swapping "pivotal" for "important" keeps the empty claim; cut the sentence or state the specific fact behind it. Do not replace one pattern with another (dashes with semicolons, "not X but Y" with "Y rather than X").

Never invent facts, sources or anecdotes to make text sound human. Where a specific detail is missing, ask for it or leave the claim out. Return the edited text, then a short list of what changed.
