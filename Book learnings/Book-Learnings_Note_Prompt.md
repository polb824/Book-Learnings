# Book-Learnings Note Prompt

Paste everything below the line, then add the PDF. Works for any non-fiction book.

---

Read the attached PDF in full, then produce **one Obsidian markdown file** of learnings in which
**every single learning is attributed to its exact source location in the book**. Save it to the
sandbox as `<Book Title> - Learnings.md` and deliver it with `DeliverArtifacts`.

## 1. Research first — do not write until this is done

This is what makes the citations accurate. Skipping it produces plausible-looking wrong page
numbers.

1. **Extract the text twice.**
   - `pdftotext -layout` → for structure, headings, and locating things
   - a **per-page** extraction with explicit `=====PAGE N=====` markers → for content
   - Use the per-page text for all quoting and citing. The layout version mangles columns and
     can truncate the main text column — do not quote from it.
2. **Establish the PDF→printed page offset.** Read the running heads/footers on 10+ pages spread
   across the book and solve for the constant. State it explicitly. **Every citation in the note
   must use the book's PRINTED page number**, not the PDF page.
3. **Build a verified reference map before drafting.** For every part, chapter, and named
   sub-section, record its start page. Source it from the **body of the book, not the table of
   contents** — TOCs are frequently wrong or offset from the text.
4. **Verify every named heading actually exists.** Search the text for it. Headings in real PDFs
   are hyphenated across line breaks, wrapped, or reworded from the TOC. Use loose regexes
   (e.g. `Sym\s*-?\s*bol\s*:`) and dump the surrounding pages to confirm.
5. **Read the "Keys"/summary/conclusion section of every chapter**, not just the case studies.
   That is where the book's actual claims live, and it is what the note should be built from.
6. **If a section's location is ambiguous, dump the neighbouring pages and resolve it.** Do not
   guess. Do not round to the nearest plausible page.

## 2. Frontmatter — exactly these fields

```yaml
---
title: <Book Title> — Learnings
author: <Author(s)>
with: <Collaborator, if credited — omit if none>
publisher: <Publisher>
year: <First publication year>
isbn: <ISBN; use isbn_hc / isbn_pbk if the book has several>
source_file: <exact filename of the supplied PDF>
type: book-notes
date_read: <today's date, YYYY-MM-DD>
tags:
  - books
  - <3–6 subject tags, lowercase, hyphenated>
---
```

## 3. Required section skeleton — in this order

Every note uses this shape. Section 1–3 and the closing sections are invariant; the middle
sections adapt to the book's own architecture.

**Header block**
- `# <Book Title> — Learnings`
- A blockquote with the book title, author, publisher
- `> [!important] How to read the citations in this note` — a callout stating the citation
  format, one worked example, and the PDF→printed page offset if one exists

**`## 1. The Core Idea (read this if nothing else)`**
The book's thesis in 2–4 sentences, then the 2–4 claims everything else rests on, each cited.
Include the single best verbatim quote as a blockquote. Close with a `> [!note]` callout if the
book has a controlling metaphor or etymology worth naming.

**`## 2. If You Remember Only Ten Things`**
Exactly ten numbered items. Each one sentence, each cited. These are the highest-leverage
ideas in the book, not a summary of its chapters.

**`## 3. How the Book Is Built`**
A fenced code block or table mapping the whole architecture — every part and chapter with its
start page. The reader must be able to navigate the book from this section alone.

**`## 4.` … `## N.` — Body sections, following the book's own structure**
One section per part/division of the book. Inside them:
- Every named type, quality, component, or step gets its own subsection or table row
- **Tables** for anything enumerable (types, qualities, laws, components, phases) — always
  with a page or source column
- Verbatim blockquotes for the strongest claims, with the attribution and citation
- Case studies named, with what each one is meant to demonstrate

**`## Cross-cutting principles`**
A table of the laws that recur across multiple chapters, each with the list of places it
appears. This is the section that turns a chapter summary into a synthesis.

**`## Full Strategy Index`**
Collapsible `<details><summary>` blocks, one per part. Inside, **every named strategy, type, or
concept in the book with its page number**. This is a lookup table, not prose. Nothing named in
the book should be missing from it.

**`## Symbol / Index sections`** (where applicable)
Any recurring metaphor, symbol, or vocabulary table, as a single table.

**`## Voices & Epigraphs`**
A table of the best epigraphs and in-text quotes: quote | attribution | source page.

**`## Bibliography / Further Reading`**
The book's own sources, plus the 2–4 that are genuinely worth following up, and why.

**`## Reading It Critically`**
- A `> [!warning]` callout stating plainly what the book is *doing* (its genre, its agenda,
  its method) rather than treating it as neutral truth
- 4–6 numbered observations about where it is strong, weak, anecdotal, dated, or ethically
  loaded — be specific and cite
- A short list of **open questions** the book raises and does not answer

**`## Where to Start, Depending on What You Want`**
A routing table: *If you want X → read section Y*. 6–9 rows, covering both "how to apply this"
and "how to defend against this."

**Footer**
A one-line restatement of the pagination convention.

## 4. Citation rules

**Format** — inline code, always backticked:

```
`Part Two · Ch. 6 · "Master the Art of Insinuation" · p. 215`
```

- Use the book's own labels for its divisions (`Part One`, `Phase Two`, `Appendix B`)
- Give the chapter number when the book numbers its chapters
- Quote the **exact section heading** from the page
- Always the **printed** page number
- Shorten to `` `p. 215` `` only when the section is unambiguous from the surrounding heading

**Attribution is mandatory.** No learning appears without a citation. If you cannot locate the
source for a claim, either find it or cut the claim. Never approximate a page number.

**Quotes** get blockquotes with the attribution and the citation on the closing line:

```markdown
> "Familiarity destroys seduction."
> `Ch. 12 · p. 281`
```

## 5. Formatting rules

- Obsidian callouts: `> [!important]`, `> [!note]`, `> [!tip]`, `> [!warning]`
- `<details><summary><strong>…</strong></summary>` for anything over ~20 lines
- Tables for enumerable facts; prose for arguments
- `---` between top-level sections
- Numbered `## N.` headings throughout
- Bold the **name** of every strategy/type/quality on first appearance
- No emoji
- Do not pad. If a section has three real learnings, write three.

## 6. Quality bar

- **Every named concept in the book appears in the Full Strategy Index.** Use it as a
  completeness check on the rest of the note.
- **Prefer the book's own words** for its core claims. Paraphrase only the connective tissue.
- **Include the counter-case.** If the book has a "Reversal", "Dangers", or "when this fails"
  section, capture it — that is the most honest part of the book and the most useful.
- **Do not soften the book's actual claims** to make them more palatable. If the book is
  manipulative, say so in *Reading It Critically* and explain the mechanism — don't launder it.
- **Do not add your own advice** to the learnings sections. Your commentary belongs in
  *Reading It Critically* and *Where to Start*, and must be visibly separated from the book's
  claims.
- Aim for a thorough note: roughly 30–75 KB depending on the book's length and density.
