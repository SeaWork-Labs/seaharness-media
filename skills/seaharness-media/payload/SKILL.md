---
name: seaharness-media
description: Generate images, videos, and songs through one media Gateway using the approved models, upload reusable references, and recover task results while keeping Media Preview click-to-open.
---

# SeaHarness Media Gateway

## Gateway contract

The only model-facing media tool is the `media` Gateway. Every `media_*` value
is a nested command, never a top-level tool:

```json
{"command":"media_generate","input":{"model":"MODEL","params":{"prompt":"PROMPT"}}}
```

Unlike file and browser domains, a media result remains inline. Do not open the
Media Preview automatically or add it from the common panel menu; the user
clicks a result when they want the larger Preview.

## Commands

- `media_upload`: pass exactly one of `file_path` or HTTPS `source_url`, plus
  optional `file_name`. Local files must be supported images inside the current
  Session workspace. Reuse the returned `cdnUrl`, `resourceId`, or `uploadId` in
  later model-native parameters.
- `media_generate`: `model`, model-native `params`, optional image `count` from
  1 to 4. Counts above one create independent image tasks and do not apply to
  video or audio models.
- `media_task`: `task_id` returned by generation or a previous query.

Use only the model ids enabled for the active Agent. Keep provider parameters
inside `params`; do not add CLI flags, proxy wrappers, authorization data, local
absolute paths, or Session identifiers. Upload temporary or local reference
images first when the model needs a durable URL.

## Reference selection by intent

Choose the source artifact from the user's meaning, not from whichever image
reference is oldest or easiest to access:

- For the first transformation of an attached image, upload that attachment and
  use its returned durable URL. A request such as "make this photo into a poster"
  refers to the attachment.
- For a follow-up that says to edit, add, remove, replace, animate, restyle, or
  vary "this", "that", "the previous image", "the poster", "the result", or
  otherwise continues the current generation, use the most recent semantically
  matching successful generated artifact URL from the prior tool result.
- Do not silently fall back to the original attachment merely because it remains
  in the Session resource manifest. Return to that attachment only when the user
  explicitly asks to start over, regenerate from the original, or names it.
- Completed `media_generate` and `media_task` results include reusable task and
  artifact references. If a referenced generation is pending, use its `taskId`
  with `media_task`. Ask the user to upload again only when neither a usable
  artifact URL nor a recoverable task reference exists.
- Image generation defaults to `microsoft_gpt_image_2_5_flare`. Image edits
  default to `microsoft_gpt_image_2_5_flare_edit`. Do not use
  `volces_seedream_5` as the editor unless the user explicitly asks for Seedream.
- URL and raw Base64 are equivalent input transports for the Flare editor; they
  do not determine which image the user meant. Prefer a generated artifact's
  HTTPS URL for follow-up edits, and use raw Base64 only when that is the
  available intended source and it fits the Gateway budget.

Keep artifact URLs in tool parameters and out of normal user-facing prose.

## Active model policy

For ordinary image requests, use exactly `microsoft_gpt_image_2_5_flare`.
For image edits, use exactly `microsoft_gpt_image_2_5_flare_edit`.
The production catalog currently enables only these two models. All other
models described below are historical parameter references, not permission to
call them. Never substitute GPT Image 2, Seedream, video, or audio models when
Flare fails or is unavailable. Report the operation status instead. The active
runtime allow-list is authoritative; a model mentioned in an old conversation
or example is not an enabled model.

## Model reference catalog

The active allow-list is read from marketplace at generation time and excludes
retired entries. Model availability can change without a Desktop release.
The reference table below also documents historical models; it does not enable
them. Apply the active model policy above before using any reference. An Agent may expose a smaller
subset through `allowedModels`; never call a model that is not in the active
Agent's allow-list. Use the public model ids in the table. The Gateway maps
`seedance_2_0[_fast]` to `spark_dance_v2_0[_fast]`; never pass a `spark_*`
id to `media_generate`. `volces_seedream_5` is sent as-is.

| Model | Output | Best use | Required input | Reference input |
| --- | --- | --- | --- | --- |
| `microsoft_gpt_image_2_5_flare` | image | Default: new high-quality image | `prompt` | No. Do not send `image` or `images`. |
| `microsoft_gpt_image_2_5_flare_edit` | image | Default editor: edit, inpaint, or outpaint existing images | `prompt`, `images` (array) and `image` (string or array) | Yes. Same sources on both fields. Never only one of them. |
| `microsoft_gpt_image_2` | image | Previous-generation text-to-image | `prompt` | No. Do not send `image` or `images`. |
| `microsoft_gpt_image_2_edit` | image | Previous-generation editor | `prompt`, `images` (array) and `image` (string or array) | Yes. Same sources on both fields. Never only one of them. |
| `volces_seedream_5` | image | Text-to-image or image-guided Seedream generation | `prompt` | Optional `image` (string or array). Never `images`. |
| `midjourney_remove_background` | image | Cut out a subject with transparent background | `imgUrl` | Yes, one URL |
| `seedance_2_0` | video | Seedance 2.0 multimodal video | `content` | Text/image/video/audio |
| `seedance_2_0_fast` | video | Faster Seedance 2.0 iteration | `content` | Text/image/video/audio |
| `mureka_song_generator` | audio | Song and music generation | `lyrics` | Optional melody/reference/vocal |

The reference catalog describes ten public ids: seven image operations, two video models, and
one audio model. `gpt_image_1_5_edit` is one of the image operations but is not
documented here; prefer the Flare editor. Audio currently means song/music
generation through Mureka; this Gateway does not currently expose text-to-speech,
speech cloning, or narration models.

Do not call `gpt_image_2`, `gpt_image_2_edit`, or `seedream_5_0`; those ids are
not the runtime public ids.

Every model is asynchronous. `media_generate` submits the request and
polls until a terminal result; use `media_task` only to recover a task that was
already created.

For image batches, prefer top-level `input.count` = 2-4 and keep provider
`params.n` at 1 or omit it. The Gateway creates independently tracked image
tasks. Do not use `count` for video or audio models.

## Intent-based parallel generation

Before generating, identify whether the user's request contains a plural
output intent: multiple images, variants, a set of assets, several covers, or
one image per item in a list. When those outputs are independent, generate them
concurrently so the user does not wait for serial task polling:

- For one prompt with independent image variants, set top-level `input.count`
  to the requested count (normally 2-4) and keep provider `params.n` at `1` or
  omit it.
- For different prompts, models, reference images, or per-item assets, emit one
  `media_generate` call per independent task in the same assistant tool-call
  batch. Keep each task id and prompt/item key separate, then aggregate results
  in the user's requested order.
- Do not parallelize a dependent chain: an edit that needs the previous image,
  a video that needs a returned frame, an upload whose URL is required by the
  next generation, or any operation whose output is an input to another.
- Bound concurrency by the active provider/model limits. If a batch is larger
  than the supported or practical limit, partition it into bounded waves while
  preserving deterministic ordering and per-task error reporting.
- After the batch completes, verify every expected artifact count, media type,
  terminal status, and URL. A partial batch must report which item keys failed;
  do not silently return only the successful subset.

### Image models

Each image model has its own reference field. Do not copy one model's field
onto another.

| Model | Reference field | Shape |
| --- | --- | --- |
| `microsoft_gpt_image_2_5_flare` | none | Text-to-image only. Omit both `image` and `images`. |
| `microsoft_gpt_image_2_5_flare_edit` | `images` and `image` | Same 1-16 sources on both fields. `images` is always an array. `image` is a string for one source and an array for two or more. Do not send only one field. |
| `microsoft_gpt_image_2` | none | Text-to-image only. Omit both `image` and `images`. |
| `microsoft_gpt_image_2_edit` | `images` and `image` | Same 1-16 sources on both fields. `images` is always an array. `image` is a string for one source and an array for two or more. Do not send only one field. |
| `volces_seedream_5` | `image` | Optional. One source is a string; multiple sources are a JSON array on the same field. Never send `images`. |
| `midjourney_remove_background` | `imgUrl` | One HTTPS URL string. |

Follow the selected model's parameter shapes exactly. Local validation is not
a substitute for the provider's contract; a rejected field may be reported as
a provider error.

**`microsoft_gpt_image_2_5_flare` / `microsoft_gpt_image_2` (new image)**

`microsoft_gpt_image_2_5_flare` is the default for a new image;
`microsoft_gpt_image_2` is the previous generation. Both take the same
parameters.

- Required: `prompt` (string, max 32,000 characters).
- This model is text-to-image only. Do not send `image` or `images`.
- Optional: `moderation` = `auto | low` (default `auto`), `n` = 1-10
  (default 1), `quality` = `low | medium | high | auto` (default `auto`),
  `output_format` = `png | jpeg | webp` (default `png`), and
  `output_compression` = 0-100 (default 100, applies to jpeg/webp).
- `size` defaults to `auto`. It accepts common sizes such as `1024x1024`,
  `1024x1536`, and `1536x1024`, or a custom `WIDTHxHEIGHT` where both sides
  are multiples of 16, the aspect ratio is at most 3:1, the longest side is at
  most 3840px, and total pixels are 655,360-8,294,400.

Example:

```json
{"command":"media_generate","input":{"model":"microsoft_gpt_image_2_5_flare","params":{"prompt":"A clean editorial product photo of a red ceramic vase","size":"1024x1024","quality":"high","output_format":"png"}}}
```

**`microsoft_gpt_image_2_5_flare_edit` / `microsoft_gpt_image_2_edit` (edit / inpaint / outpaint)**

`microsoft_gpt_image_2_5_flare_edit` is the default editor.
`microsoft_gpt_image_2_edit` is the previous generation and takes the same
parameters. Use one of them for any request that edits, restyles, recolors,
inpaints, or outpaints an existing image.

The provider reads `params.image`. Send the same source list on both fields in
one call. Do not send only `images`. Do not send only `image`. Do not invent
`image[0]`. Do not copy this dual-field pattern onto Seedream or onto the
generate models.

- Required: `prompt`, `images`, and `image`.
- `images` is always a JSON array of 1-16 strings, even for one source.
- `image` is a string when there is one source, and a JSON array when there
  are two or more sources. Keep the same URLs or Base64 values, in the same
  order, as `images`.
- Each source is a public HTTPS URL (including the durable `cdnUrl` returned
  by `media_upload`) or raw Base64 image data. Pass Base64 without a
  `data:image/...;base64,` prefix. Local paths, `http://` URLs, and data URIs
  are not valid sources; the provider rejects them rather than the Gateway.
- For a Session-workspace file, a temporary URL, or a payload larger than the
  active Gateway parameter budget, call `media_upload` first and put the
  returned `cdnUrl` into both fields.
- If the provider returns `image is required`, retry the same call with
  `image` added; do not drop `images`. If it rejects the reference count, send
  `images` as an array of 1-16 entries; do not drop `image`. Do not fall back to
  `volces_seedream_5` unless the user asked for Seedream.
- Optional `mask` is an object with `file_id` or `image_url`; when omitted,
  the whole input image may be edited. The mask should match the source image
  dimensions/format and include an alpha channel.
- Optional `background` = `auto | opaque` (transparent is not currently
  supported), `moderation` = `auto | low`, `quality` =
  `low | medium | high | auto`, `output_format` = `png | jpeg | webp`,
  `output_compression` = 0-100, `size` (same GPT Image 2 constraints),
  `n` = 1-10, and `user`.

Single-image example (one source: `images` is a one-element array, `image`
is the same string):

```json
{"command":"media_generate","input":{"model":"microsoft_gpt_image_2_5_flare_edit","params":{"prompt":"Change the color scheme to red","images":["https://cdn.example/source.png"],"image":"https://cdn.example/source.png"}}}
```

Multi-image example (two or more sources: both fields are arrays, same
order):

```json
{"command":"media_generate","input":{"model":"microsoft_gpt_image_2_5_flare_edit","params":{"prompt":"Combine the product from the first image with the lighting of the second","images":["https://cdn.example/product.png","https://cdn.example/lighting.png"],"image":["https://cdn.example/product.png","https://cdn.example/lighting.png"]}}}
```

**`volces_seedream_5` (Seedream image)**

- Required: `prompt` (Chinese or English).
- Optional `image` is this model's reference field, not `images`. One source
  is a string (`"image": "https://..."`). Multiple sources stay on the same
  field as a JSON array (`"image": ["https://...", "..."]`). Do not send
  `images` to Seedream.
- Supported reference formats include jpeg/png/webp/bmp/tiff/gif, up to 10MB,
  with dimensions above 14px and total pixels up to 6000x6000. Seedream
  base64 may use a `data:image/<format>;base64,<data>` prefix.
- `size` accepts `2K`, `4K`, or an explicit `WIDTHxHEIGHT` (do not mix the
  two forms). `n` defaults to 1 and `seed` defaults to -1.
- `response_format` = `url | b64_json` (default `url`), `watermark` defaults
  to false, and `sequential_image_generation` = `auto | disabled` (default
  `disabled`). When it is `auto`, optionally set
  `sequential_image_generation_options.max_n`.
- `optimize_prompt_options.mode` = `standard | fast` (default `standard`),
  and `tools[].type` currently supports `web_search`. Keep `stream` false or
  omit it because the Gateway owns task polling. Do not set `guidance_scale`;
  the live Spec marks it unsupported for this model.

Text-to-image example (no reference):

```json
{"command":"media_generate","input":{"model":"volces_seedream_5","params":{"prompt":"A red ceramic vase on a marble table, studio lighting","size":"2K"}}}
```

Single-reference example:

```json
{"command":"media_generate","input":{"model":"volces_seedream_5","params":{"prompt":"Keep the product, change the background to a sunlit kitchen","image":"https://cdn.example/source.png"}}}
```

**`midjourney_remove_background` (background removal)**

- Required: `imgUrl`, a valid HTTP/HTTPS URL up to 1024 characters.
- Upload a local image with `media_upload` first; pass its returned durable
  URL as `imgUrl`. There are no other model parameters.

### Video models

`seedance_2_0` and `seedance_2_0_fast` use the same parameter contract (their
backend Spec ids are `spark_dance_v2_0` and `spark_dance_v2_0_fast`).
They differ in quality/latency, so prefer `seedance_2_0_fast` for drafts and
`seedance_2_0` for final-quality output.

- Required: `content`, an array of typed inputs. Each item has `type` =
  `text | image_url | video_url | audio_url | draft_task`.
- `text` items carry `text`. `image_url`, `video_url`, and `audio_url` items
  carry `{ "url": "..." }`. For a local image, call `media_upload` first and
  pass its returned durable URL. The current Gateway does not upload local
  video/audio files; use an existing HTTPS URL or a provider-issued compatible
  asset reference for those inputs.
- For frame/reference roles, set `role` = `first_frame | last_frame |
  reference_image | reference_video | reference_audio`. First-frame,
  last-frame, and reference-image modes are mutually exclusive. Audio cannot be
  the only input; include at least one image or video.
- `resolution` = `480p | 720p | 1080p`, `ratio` = `16:9 | 4:3 | 1:1 |
  3:4 | 9:16 | 21:9 | adaptive`, `duration` defaults to 5 seconds and accepts
  4-15 seconds or -1 (automatic). `duration` and `frames` are mutually
  exclusive; `frames` is not supported by Seedance 2.0.
- `generate_audio` defaults to true. `return_last_frame`, `camera_fixed`,
  and `watermark` default to false. `seed` defaults to -1.
- `service_tier` = `default | flex`, but Seedance 2.0/2.0 Fast currently use
  `default`; `execution_expires_after` defaults to 172800 seconds and accepts
  3600-259200. `tools[].type` currently supports `web_search`.
- Do not set `draft` or `frames`; the live Spec marks both as unsupported by
  Seedance 2.0. Omit `callback_url` because `media_generate` already polls.
  Optional `safety_identifier` is an English end-user identifier of at most 64
  characters.
- Do not send real-person face reference images/videos. For a continuous
  sequence, request `return_last_frame` and feed the returned frame as the
  next request's `first_frame`.

Text-only example:

```json
{"command":"media_generate","input":{"model":"seedance_2_0_fast","params":{"content":[{"type":"text","text":"A paper boat crossing a sunlit stream, gentle camera movement"}],"ratio":"16:9","duration":5,"generate_audio":true}}}
```

Image-to-video example:

```json
{"command":"media_generate","input":{"model":"seedance_2_0","params":{"content":[{"type":"image_url","role":"first_frame","image_url":{"url":"REFERENCE_URL"}}],"resolution":"720p","duration":5}}}
```

### Audio model

**`mureka_song_generator` (song/music)**

- Required: `lyrics` (max 3,000 characters). `prompt` is optional and accepts
  up to 1,024 characters for genre, instrumentation, mood, and vocal direction.
- `n` defaults to 2 and accepts 1-3; it is independently billable per output.
- When provider file ids are already available, pass `melody_id` for a melody
  (cannot be combined with other controls), `reference_id` for a reference
  track, or `vocal_id` for a selected voice. These are provider file ids, not
  ordinary CDN URLs or `media_upload` ids; omit them unless the active runtime
  has supplied a compatible id.
- Valid combinations are: `lyrics` alone; `lyrics + prompt`; `lyrics +
  prompt + vocal_id`; `lyrics + reference_id`; `lyrics + reference_id +
  vocal_id`; or `lyrics + vocal_id`. Do not combine `melody_id` with any of
  `prompt`, `reference_id`, or `vocal_id`.
- The upstream Spec accepts `stream`, but this Gateway waits for terminal task
  output and does not expose an intermediate player; omit `stream` for normal
  calls.

Example:

```json
{"command":"media_generate","input":{"model":"mureka_song_generator","params":{"lyrics":"[Verse]\n晚风吹过海岸线\n我们把故事唱一遍","prompt":"warm pop ballad, intimate vocal","n":1}}}
```

## Workflow

1. Identify the requested media type and an enabled model.
2. Resolve the intended source using the reference-selection rules above, then
   upload required local/temporary references once and substitute durable
   returned resources into the model parameters.
3. Call `media_generate`. It waits for normal asynchronous completion and
   returns task and artifact metadata.
4. Use `media_task` only for recovery or an explicitly pending task.
5. Verify completed status, artifact count, media type, and returned URLs. Keep
   the result card inline and let the user's click open Media Preview.

Use provider error detail only to correct model parameters. In user-facing text,
report the concise operation status without exposing tokens, internal execution
rules, or private provider diagnostics.
