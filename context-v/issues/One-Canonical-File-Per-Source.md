---
title: "One canonical file per source"
lede: "When one source is used in many notes, its details should live in one file. Our citations and players copy them instead."
date_created: 2026-12-02
date_modified: 2026-12-02
date_authored_initial_draft: 2026-12-02
date_authored_current_draft: 2026-12-02
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
at_semantic_version: 0.0.0.1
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

Content Farm works best when a source that matters is **one file**. Notes then point to that file. Otherwise the same title, author and link get copied into 5 to 25 places, and a fix in one never reaches the rest.

Not every source needs this. A passing link can stay a link. So: **sometimes canonical, by choice.**

## The problem

**Players copy.** Stenographer 0.3.0's `media` block copies the link, title and channel into every note, even when a transcript note already holds all three.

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

### 1. The media block can point to a file

````markdown
```media
source: [[How VCs Are Putting AI Agents to Work]]
start: 1:30
```
````

The player reads the link, title, creator and transcript **from that file each time it draws**. Fix the file, and every player is fixed.

- A block has `source` **or** `url`. A passing embed keeps using `url`.
- Other lines still work, and win over the file. They're for that one use, such as `start`.
- If the file is gone, say so in the block. Obsidian updates wikilinks on rename only where it recognizes them, so **test a rename inside a code block first.** If it doesn't update, Stenographer must do it.
- `source` is a file here. It's not the name of a site, which we decided to leave out.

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
| Stenographer | `source:` in the block, in the embed window, and in players added automatically |
| Cite Wide | Find a source note by link. Promote that note, instead of always using `Citations/<hex>.md` |
| Metafetch | Not checked. It writes `url` and `og_*` fields |
| Perplexed | Not checked |
| LFM and sites | Read the file while building. If it isn't published, show nothing about it |

## Open questions

- Is the transcript note itself the source file, or does a source file link to it?
- A meeting is a private source. Can it be canonical without ever being published?
- Should players already placed with `url` be offered an upgrade?
- Does a repeated `[^hex]` footnote become a reference to the file too, or is the shared id enough?

## Next step

Agree on the first two questions. Then Stenographer's `source:` is small, and Cite Wide's lookup is its own spec.

## Related

- Stenographer: `context-v/specs/Meeting-Transcripts-And-Names.md`
- Cite Wide: `context-v/specs/Promote-to-Canonical-Source.md`, `context-v/blueprints/Lossless-Citation-Standards.md`
- LFM: `context-v/specs/Maintain-Media-Blocks.md`
