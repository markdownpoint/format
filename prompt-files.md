# Prompt files

When an AI service makes a song, a picture, a video, or a 3D model for a presentation, save the prompt you gave the service in a prompt file beside the media file. Later, you or an agent can read the prompt file to make the media file again or to make another one like it.

## The name and the folder

The prompt file's name is the media file's name and extension followed by `.prompt.md`. Save the prompt file in the same folder as the media file.

```
My talk/
  media/
    Linux music (film cut).wav
    Linux music (film cut).wav.prompt.md
```

Write one prompt file for each media file that an AI service made. That includes a 3D model an agent makes with Meshy through MarkdownPoint. When you make a media file again and save it under the same name, write its prompt file again.

A picture that MarkdownPoint generates from an image's `prompt` gets no prompt file. Its prompt is already in `presentation.mdpoint`.

## The frontmatter

A prompt file starts with YAML frontmatter that has these keys. Leave out a key whose value you don't know or that doesn't apply, such as `Reasoning effort` for Suno.

| Key | Value |
|---|---|
| `Prompt written by` | The model that wrote the prompt. When a person wrote it, this block has only a `Person` key with their name. Always include this block. |
| `Media made by` | The model that made the media file. |
| `Date Created` | The day the service made the media file, such as `2026-12-08`. |
| `Source URL` | The address of the media file's page on the service's website. |

A block that names a model uses these keys.

| Key | Value |
|---|---|
| `Model provider` | The company that makes the model, such as `Anthropic` or `Suno`. |
| `Model` | The model's name without its version, such as `Claude Opus` or `Suno`. |
| `Version` | The model's version, such as `"5.5"` or `v6`. Put a version that looks like a number in quotes. Without quotes, `5.10` is read as the number `5.1`. |
| `Reasoning effort` | The reasoning effort the model used, such as `xhigh`. |

In [IPTC Photo Metadata 2025.1](https://www.iptc.org/std/photometadata/specification/IPTC-PhotoMetadata-2025.1.html), the `Prompt written by` block is AI Prompt Writer Name. The `Model` and `Version` in the `Media made by` block are AI System Used and AI System Version Used.

## The prompt

After the frontmatter, write the prompt under a `## Prompt` heading. IPTC calls this prompt AI Prompt Information. Include what you told the service to leave out, such as a negative prompt. Put the prompt in a code block exactly as you sent it. No Markdown app changes the line breaks or brackets inside a code block.

When the service has several fields for the prompt, such as Suno's style and lyrics, give each field a `###` heading with the name the service uses for it. Put the field's words in a code block under its heading.

Some services change the prompt and send back the one they used. Add that prompt under `## Revised prompt`.

## Settings and edits

Under `## Settings`, list the other choices you sent with the prompt, such as a seed, a size, or a length. If someone cut, cropped, faded, or otherwise changed the file after the service made it, list each change under `## Edits`. Both sections are optional.

## What MarkdownPoint does with a prompt file

MarkdownPoint doesn't read prompt files. A prompt file is your own file in the presentation's folder. The Media list doesn't show it, and “File › Clean Up…” doesn't list it. It's never in a view link you publish.

When you rename, move, or delete a file in the Media list, MarkdownPoint leaves the prompt file where it was. Make the same change to the prompt file yourself.

## A song for a film

The music in a 40-second film about MarkdownPoint on Linux came from Suno. The song was 87 seconds long and was cut to fit the film. This is its prompt file, `media/Linux music (film cut).wav.prompt.md`:

~~~~markdown
---
Prompt written by:
  Model provider: Anthropic
  Model: Claude Opus
  Version: "5.5"
  Reasoning effort: xhigh
Media made by:
  Model provider: Suno
  Model: Suno
  Version: v6
Date Created: 2026-12-08
Source URL: https://suno.com/song/06bd12bb-d911-4c32-bdd2-dab5a739f30b
---

## Prompt

### Style

```text
instrumental cyberpunk big beat electronic rock, 140 BPM, crunchy breakbeat drums, fat acid synth bass line, distorted electric guitar stabs, glitchy arpeggiated synths, energetic and upbeat, futuristic city at night, tight modern mix, no vocals
```

### Exclude styles

```text
vocals, singing, rap, choir, vocal chops, spoken word, brass, orchestral, strings, cinematic, epic, trailer, dramatic, trap 808, piano ballad, lo-fi, acoustic guitar
```

### Lyrics

```text
[Intro: arpeggiated synth alone]
[Build: breakbeat and bass enter]
[Stop: one beat of silence]
[Drop: full band, guitar stabs]
[Drop continues]
[Breakdown: drums out, synth and bass]
[Build-up: snare roll]
[Drop: full band]
[Outro: final hit, the chord rings out]
```

## Settings

- Title: Linux beta launch C (breakbeat)
- Instrumental: on
- Style influence: 0.85
- Duration: 85 seconds, not strict

## Edits

- The 87-second song was cut to 39.97 seconds. Nine pieces of it were cut at bar lines and joined. Each join has a 4 ms crossfade.
- A one-bar break plays later than it does in the song.
- The last bar plays three more times to make the final chord ring out longer.
- The file starts about 1 second into the song.
- The file has no fades. The presentation's soundtrack fades in over 0.2 seconds and out over 2.5 seconds.
~~~~
