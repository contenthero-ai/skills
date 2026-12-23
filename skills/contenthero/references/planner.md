# Planner: spaces, stages, cards, posts

The planner is where an idea becomes a scheduled or published post.

## The vocabulary changed, and it changed in two directions at once

Read this before anything else in this file, because prose written against the old surface
reads as though the whole family was deleted. It was not.

- What used to be a **post** is now a **card**: one piece of work.
- What used to be a **destination** is now a **post**: how a card reaches ONE platform. A card
  holds one post per platform.
- **`publish_post` survived both renames** and takes a `cardId`.

The hierarchy, top to bottom: **Space → Stage → Card → Post.** A space is a board. Stages are
its columns. Cards move between stages. Posts hang off a card, one per platform.

## Everything is scoped to a space, and the default is a trap

⚠️ **`list_cards` and `list_stages` without a `spaceId` read the account's DEFAULT board only,
and cards on any other board are absent with nothing in the response saying so.** Search misses
them too. Once a user has more than one space, an unscoped read quietly lies.

**Call `list_spaces` first**, pick the board, and pass its id to everything after. Use
`get_space` when you need one board's live card count on its own.

Stages are per-space and user-customizable: two spaces can each hold a stage called "Published"
with different ids. **Never resolve a stage name against the wrong board.** `list_stages` for the
real columns, then pass a stage id (most stable), slug, or name.

`create_card` follows the same rule: **without `spaceId` it lands on the default board.** Its
`stage` argument decides the space when you pass a stage id, and a `spaceId` that disagrees is
rejected rather than guessed.

## Building a card

1. `create_card` with the title and the primary platform. Keep the title short: a long one wraps
   and makes the column unreadable.
2. `update_card` for the body (notes, cover) and for its posts and assets.
3. `publish_post` when it is approved, or set `scheduledAt` and let it go at its time.

### Writing `notes` means reading the card first

⛔ **The other mistake that loses work, and this one is silent.** A card's notes have several
independent writers: this surface, the CLI, the board's own panel, and the user typing into it
right now. Every one of them reads the whole document, edits it, and writes it back whole.

**`get_card`, compose your version from what it returned, and pass its `revision` back as
`expectedRevision`.** A `notes` write without it is refused outright rather than guessed at.

If the card changed while you were composing, the call fails and **the refusal carries the current
`notes` and `revision` with it**, so you already have what you need: merge your change onto what
came back and send it again with the revision that came back. Do not re-read, and do not add one
to the revision yourself. It advances only when the notes actually change, so a title edit or an
identical save leaves it where it was.

### `posts` and `assets` replace the whole set

⛔ **The mistake that loses work.** Both fields are declarative. Send one post and every other
platform on that card is deleted. Send one asset and the rest of the carousel goes with it.

**`get_card` first, then send the complete set you want to end up with.** Posts key on platform.
Assets key on id, and **the array order is the carousel order**, so reordering is just sending
the same ids in a different sequence. Keep an existing asset by id; add a new one as below.

### What a card can hold, and how to attach each

A card's `assets` hold four kinds of thing. **Add each by exactly one reference**; an entry that
names two, or none, is refused.

| To attach | Send | Where the id comes from |
|---|---|---|
| **Media**: a generation, a file uploaded from the user's device, or a file or video page imported from the web | `{ "outputId": "<id>" }` (`"<id>-2"` for variation 2) | the generate call; `create_upload`, the PUT, then `complete_upload` for a local file; `import` with `url` for a file or a video page at a url |
| A **link** | `{ "assetUrl": "https://..." }` | any web address; nothing is copied |
| An **inspiration post**, shown on the card's Inspiration tab | `{ "contentId": "<id>" }` | `list_content` or `get_content`, or a card's existing inspiration asset (`get_card` returns it as `contentId`) |
| An **editor or canvas project** | `{ "projectId": "<id>" }` | `list_projects` for one that exists; for a new one, pass `cardId` to `create_project`, or to `import` with `pptxUrl` or `canvaDesignId`, and it is linked in the same call |

A file the user has on their machine or somewhere on the web is **media**: upload or import it
first, then attach its `outputId`. Sending a file's url as `assetUrl` only links to it, so the
card breaks when that address does.

⛔ **An inspiration post is attached by `contentId`, never by its url.** A post's permalink sent
as `assetUrl` becomes a plain link, not inspiration, and `assetType: "inspiration"` with a url is
refused. The same goes for a project: `projectId`, never the editor's url.

To add one thing to a card that already has assets, read it, append, and send the whole list:

```json
{ "cardId": "<card>", "assets": [
  { "id": "<existing asset>" },
  { "contentId": "<the outlier this script came from>" },
  { "projectId": "<the edit it became>" }
] }
```

Attach the posts a piece drew from when you create it. The Inspiration tab is where the user
checks what an idea was built on, and `get_card` reads each one back with its creator, outlier
score and a content id for `get_content`.

### Shaping a post for its platform

Do not guess a platform's fields. `get_schema` with kind `platform` shows what the account can publish to and
whether a connected account exists for each. Adding a `platform` returns the real shape: the fields,
the enums, and the character limits per format (post, reel, short, story, thread). Ground
`platformSettings` against that.

Each post needs a connected account. `list_connected_accounts` for the targets,
`get_connected_account` to confirm one can actually publish before you attach it. Connecting an
account happens in the app; you cannot do it from here.

## Scheduling and publishing

`scheduledAt` on `update_card` sets the time on the card **and every post** on it; pass `null` to
clear. Give an individual post its own `scheduledAt` to override for that platform.

`publish_post` goes out **now**, to every post on the card or to one named platform. It needs the
`publish:write` scope, and holding that scope is the account owner's standing consent to
autonomous publishing.

⛔ **Confirm the copy, the media, the platforms and the timing with the user before either
call.** Prefer scheduling. Publishing is public and cannot be undone from here.

## Moving work around

- **Between stages:** `update_card` with a `stage`. A card entering a stage goes to the TOP of
  it; the board reads newest-first.
- **Between spaces:** `update_card` with a `spaceId`. Without a stage it lands in the target's
  stage whose slug matches its current one, or that space's first stage.
- **In bulk:** pass `cardIds` to move a selection in one call. Fields that describe ONE card
  (title, notes, cover) still need exactly one.

## Organizing the board

`create_space` makes a new board; `duplicateFrom` copies another board's STAGES and never its
cards, so the new board arrives with the columns and none of the work. `update_space` renames or
re-covers it and is a PATCH, so omitting a field leaves it alone.

`create_stage` adds a column, placed with `afterId`/`beforeId`, or at the end. The slug is
derived from the name and is not settable. `update_stage` renames, recolors or moves one, and
**requires `spaceId`**, because a stage id alone does not tell the server which board you mean.

⚠️ **Renaming a column away from "Published" stops publishing auto-moving cards into it.**

`delete_stage` needs a `targetStageId` unless the column is empty: the server refuses to silently
drop the cards in it, tells you how many there are, and moves them in the same transaction.
`delete` (assetType `space`) refuses outright while it still holds cards, because the delete cascades to every
card, cover, caption, post and schedule in it. **Archive the board instead** unless the user
means it.

Tags are per-account labels: `list_tags`, `create_tag`, `update_tag`, `delete` (assetType `tag`), and attach
them when you create or update a card.

## Where the other workflows meet this one

- Copy for a card comes from `references/voice-synthesis.md`, grounded per
  `references/grounding.md`. Never publish words the user has not approved.
- Media for a card comes from `references/generating.md` or the library
  (`references/media-library.md`).
- Errors and scopes: `references/troubleshooting.md`.
