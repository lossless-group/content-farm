---
title: "One canonical file per source"
lede: "When one source is used in many notes, it should have one file. Every note that uses it should link there."
date_created: 2026-12-02
date_modified: 2026-12-02
date_authored_initial_draft: 2026-12-02
date_authored_current_draft: 2026-12-02
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
at_semantic_version: 0.0.0.2
status: Open
tags:
  - Canonical-Sources
  - Citations
  - Embeds
  - Cite-Wide
  - Stenographer
site_uuid: 9ff101bf-dda6-4ac4-a2b7-6a3bfd0a441a
hex_code: cavzs4
publish: true
type: Issues
---

# One canonical file per source

## The idea

A source that matters gets **one file**, and every note that uses it links to that file. Then the file's backlinks show everywhere it's used.

**Repeating the source's web link is fine.** The goal is to keep track, not to remove every copy. And not every source needs a file.

## The problem

**Players weren't tracked.** In Stenographer 0.3.0, the link to the transcript sits inside the `media` block. We tested it: Obsidian doesn't count links inside code blocks. There's no backlink, and renaming the file breaks the link.

**Two plugins can each make "the" file for one video:**

| Plugin | File | Link is in | Creator is in | Main id |
|---|---|---|---|---|
| Stenographer | `Sources/Transcripts/<title>.md` | `youtube_url` and similar | `channel` | None |
| Cite Wide | `Citations/<hex>.md` | `url` | `authors`, `publisher` | `hexId` |

Neither knows about the other.

## What we found (2026-12-02)

In five of our vault's folders, not following linked folders:

- 994 different YouTube videos are linked, and **149 of them more than once**.
- `Citations` has 75 files. None is marked `canonical: true` yet.
- There are 13 transcript notes.

Cite Wide already has two useful pieces: **Promote to canonical source**, and **Copy citation for this note**, which cites any source note.

## Proposal

### 1. Put the wikilink below the block

````markdown
```media
url: https://youtu.be/Far1CjLJgXY
title: How VCs Are Putting AI Agents to Work
```
Source: [[How VCs Are Putting AI Agents to Work]]
````

The block keeps its own link, so it plays by itself. The wikilink gives a backlink and survives renames. Tested in Obsidian. Shipped in Stenographer 0.3.1.

### 2. One source, one file

- **Whichever file exists first is the canonical one.** Match on the cleaned link, so `youtu.be/X?si=…` and `youtube.com/watch?v=X` are the same video.
- Before making a file, each plugin looks for one with the same link and offers it.
- Cite Wide adds its citation id to that file, instead of making a second one.
- The same file holds the transcript, or links to it.

### 3. Agree on names, not code

Each plugin stands alone, so this is a set of frontmatter names that each reads. None needs another installed. Cite Wide's schema comes first, since it's the most complete: see its `Lossless-Citation-Standards` blueprint.

| Meaning | Read in this order |
|---|---|
| Link | `url`, `first_accessed_at_url`, `*_url`, `source` |
| Creator | `authors`, `channel`, `publisher` |
| Canonical | `canonical: true` |
| Citation id | `reference_hexcode`, `hexId` |

`*_url` must skip `publisher_url` and image links.

## Who is affected

| Where | Change |
|---|---|
| Stenographer | A `Source` line below each player (shipped in 0.3.1) |
| Cite Wide | Find a source note by link. Promote that note, instead of always using `Citations/<hex>.md` |
| Metafetch | Not checked. It writes `url` and `og_*` fields |
| Perplexed | Not checked |
| LFM and sites | Read the file while building. If it isn't published, show nothing about it |

## Open questions

- Is the transcript note itself the source file, or does a source file link to it?
- A meeting is a private source. Can it be canonical without ever being published?
- Should players already placed with `url` be offered an upgrade?
- Should a footnote also carry a wikilink to its source file, so it shows in backlinks?

## Next step

Agree on the first two questions. Then Cite Wide's lookup is its own spec.

## Related

- Stenographer: `context-v/specs/Meeting-Transcripts-And-Names.md`
- Cite Wide: `context-v/specs/Promote-to-Canonical-Source.md`, `context-v/blueprints/Lossless-Citation-Standards.md`
- LFM: `context-v/specs/Maintain-Media-Blocks.md`
