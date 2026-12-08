# 🔤 Base64 Tool

Encode and decode Base64 in your browser — fully UTF-8 safe, so emoji and accented characters survive the round trip.

## What it does

Base64 Tool converts text to Base64 and back. That sounds simple, but the
classic browser one-liner (`btoa`) breaks the moment your text contains
anything outside plain ASCII — an accented letter, a curly quote, an emoji
— and throws an error or silently mangles the output. This tool encodes
your text to UTF-8 bytes first, so **any** text you can type or paste
round-trips exactly.

Use it for the everyday jobs: inspecting a Base64 blob you found in a
header, a token, a data URI, or a config value; preparing encoded text for
an API; or checking what an encoded string actually says before you trust
it.

## Features

- **Encode and Decode** in both directions from the same screen.
- **Fully UTF-8 safe** — emoji, accented characters, CJK text, and mixed
  scripts all encode and decode correctly.
- **Handles long input** — encoding processes the byte stream in chunks,
  so large pasted text does not hit call-stack limits.
- **Tolerant decoding** — whitespace and line breaks inside pasted Base64
  are stripped automatically before decoding.
- **Clear error reporting** — invalid Base64 produces a readable error
  message instead of garbage output.
- **Swap button** — moves the output back into the input so you can
  immediately run the reverse operation.
- **Copy output** button and a **Clear** button to reset everything.

## How to use

1. Type or paste your text into the **Input** box.
2. Click **Encode →** to get Base64, or **← Decode** to turn Base64 back
   into text.
3. Read the result in the **Output** box and click **Copy output**.
4. To check your work, click **⇅ Swap** and run the opposite operation —
   you should get your original text back, character for character.

## Example

Encoding:

```
SensiCode99
```

becomes:

```
U2Vuc2lDb2RlOTk=
```

And the case that breaks naive tools — text with an accent and an emoji:

```
héllo 👋
```

encodes to `aMOpbGxvIPCfkYs=` and decodes back to exactly `héllo 👋`.

## Run it

This tool is **one self-contained `index.html` file**. There is nothing to
install and nothing to build:

- Download or clone this repo and open `index.html` in any modern browser.
- Or just double-click the file — it works from `file://` too.

It works **fully offline**, has **no dependencies**, and **no data ever
leaves your device**.

**Live demo:** https://sensicode99.github.io/base64-tool/

Project demos are also linked from the author's site:
https://sensicode99.com

## Tech note

Vanilla HTML, CSS, and JavaScript in a single file. Zero external assets —
no frameworks, no CDNs, no fonts, no trackers. Encoding runs through
`TextEncoder` so the input becomes proper UTF-8 bytes before `btoa`;
decoding reverses the process with `atob` and `TextDecoder`. Large inputs
are converted in 32 KB chunks.

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 SensiCode99 — https://github.com/SensiCode99
