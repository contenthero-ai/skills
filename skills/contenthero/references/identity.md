# Identity: avatars, looks, voices, reference sheets, Kling elements

The reusable library that keeps a person, character or product **on-model across many
outputs**. Reach for it whenever the user wants the same subject twice.

## Avatars and their looks

An avatar is a saved subject with a base look, a set of alternate looks, and a
`defaultVoiceId`. `list_avatars` to browse, `get_avatar` for one avatar's full detail and all
its looks.

### Creating one spends credits and does not finish when it returns

`create_avatar` **spends credits**, so preview with `getCost` first and tell the user the number.

Two ways to make one, and they produce different things:

- **Supply `referenceImageUrls`** and the avatar becomes a likeness of a real person from their
  photos.
- **Omit them** and the character is invented from the description and traits.

⚠️ **It returns as soon as the record exists, not when the avatar is usable.** It comes back at
status `processing` with no image, because its first look is still rendering. **Poll `get_avatar`
until status is `completed`** before feeding it into anything. Handing the id straight to a
generation gets you an error or an empty reference.

`update_avatar` renames one or changes its default look. Setting the default voice to none clears
it. `delete_avatar` is a soft delete and **its looks survive**, which matters: deleting an avatar
does not orphan the images you already generated with it.

Looks are added from images you already own, and removing one trashes it with a recovery window
rather than destroying it.

## Voices

Lip-sync and text-to-speech both need a `voiceId`. `list_voices` to browse the account's voices or, with scope
`library`, the ElevenLabs Voice Library; `get_voice` for one; `save_voice` to keep one or rename it. A generation saves
the voice it uses.

**Creating or cloning a voice happens in the app**; there is no tool for it, so do not promise one. An avatar's
`defaultVoiceId` is the natural choice when animating that avatar, and using a different voice for a familiar face is
usually a mistake worth flagging. A `rateMultiplier` on a voice multiplies the price of a generation with it.

## Reference sheets

A reference sheet is a dense multi-panel image capturing a subject from many angles and poses. It is the
strongest tool available for consistency, because one image carries the whole subject.

Produce one with `generate_image` and a reference-sheet model (`get_model` names its sheet types and
the inputs it takes), from a source image in `referenceImages`, a written description, or both.
The number of panels (`panelCount`) and the sheet's `aspectRatio` are settable; each has a default per sheet type, so
leave them out unless the use needs something else, and read the allowed range and ratios from `get_model` rather
than guessing. A value outside them is refused with the limits named.
Reference sheets are stored as ordinary media, so `list_media` finds them again later.

Reuse a reference sheet by passing it into a later generation's reference inputs, exactly like any other
image. The recipe is in `chaining.md`.

## Kling elements

A Kling element is Kling 3.0's saved reference for one character, location or prop: 2-4 images (or one video) of it
under a name, so the subject stays consistent across Kling video generations. `list_kling_elements` to browse,
`get_kling_element` for one, `create_kling_element` to save a new one, `update_kling_element` to rename or recategorize
it, `delete_kling_element` to drop it.

Its images may be output-ids, so generate the angle shots first and assemble the Kling element from them. Category
`auto` lets the server classify it from its images rather than making you choose. The description is what makes it
findable later, so write a real one.

Use it through `generate_video`'s `klingElements` by `klingElementId`, and name it in the prompt as `@name`, with a
`startFrame` alongside. The recipe is in `media-inputs.md`.

## Choosing between them

| The user wants | Reach for |
|---|---|
| The same person across many posts | An avatar, and its look as a reference |
| A subject held consistent from several angles | A reference sheet |
| A saved face to speak | An avatar's look plus its `defaultVoiceId`, into lip-sync |
| A character, location or prop kept consistent across Kling videos | A Kling element |
| One-off with no consistency requirement | Nothing here. Just generate. |

Kling elements and avatars overlap in spirit and differ in use: a Kling element is a saved reference that Kling 3.0
video generation reads, an avatar is a subject you generate and animate.

## Cache, then revalidate

Write the chosen avatar and look ids to `.contenthero/context.md` so later work reuses them.
⛔ **Revalidate with `get_avatar` before spending on a cached id.** It may have been deleted or
archived since, and discovering that after a paid video render is expensive.
