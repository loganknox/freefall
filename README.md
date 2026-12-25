<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="branding/hero.png">
  <img src="branding/hero.webp" alt="Freefall. Talk, and it clicks." width="100%">
</picture></p>

### Say what you want done. Freefall looks at the screen, then clicks and types for you.

<img src="assets/freefall-feature-modes.png" alt="Three modes: dry-run shows the plan, background works inside one app, drive uses your real mouse and keyboard" width="100%">

You choose how much control it gets. **Dry-run** shows what it would do. **Background** works inside one app while your pointer stays put. **Drive** uses your real mouse and keyboard.

Press <kbd>Esc</kbd> twice and everything stops.

<br>

## How a sentence becomes a click

1. You speak. Freefall sends your words and the screen to a small program on your computer, the brain.
2. The brain asks the model you chose, which answers with one action per line.
3. A safety gate checks each action. It asks you before it sends, deletes, pays or signs in.
4. Freefall clicks or types, looks at the screen again and goes on.

The model can be OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek or a local server.

It also works as an MCP server with nine tools, so another agent can ask it to look, point and act.

<br>

## Install

On a Mac with Apple silicon and macOS 14 or later, build it from the source:

```sh
git clone https://github.com/loganknox/freefall && cd freefall
make app
open app/build/Freefall.app
```

Ready-made downloads, including the Windows and Linux previews, are on the [releases page](https://github.com/walidboulanouar/freefall/releases). Look-alike sites exist, so use only that page.

<br>

## Before you turn it on

- With a cloud model, your screen, voice and app text go to that provider. The whole screen is the default. Private mode limits it to one app, and a local model keeps everything on your machine.
- It needs permission to record the screen, use the microphone and control the computer.
- The app is free. Your model provider charges for its own use.
- The builds are not notarized by Apple, and this is an early version.
- Freefall is independent from OpenAI.

<br>

## Licence and credits

[MIT](LICENSE), copyright 2026 Freefall contributors.

Logan Knox edition, 25 December 2026: new covers, graphics and README, without the original automation files. Based on [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) by Walid Boulanouar and the Freefall contributors, who wrote the software.

<br>

<a href="https://github.com/loganknox"><picture><source media="(prefers-reduced-motion: reduce)" srcset="branding/sign-still.svg"><img src="branding/sign.svg" alt="Logan Knox" width="100%"></picture></a>
