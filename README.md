# Local Forge

**Ask Codex to review a plan without copying it between chats.**

Local Forge is a desktop app for macOS, Windows & Linux. It brings Claude Code, Codex & other AI agents into one workspace.

Hand a task from one agent to another and get the answer back in the same chat. Run a workflow that takes a GitHub
issue from plan to pull request. Give your agents memory, a schedule, a real browser and a voice.

[**Download the desktop beta**](#download) · [What is Local Forge?](#what-is-local-forge) · [Try a review](#try-a-review) · [Check compatibility](#which-agents-can-i-use) · [Release notes](https://github.com/simple-container-com/local-forge-releases/releases)

## What is Local Forge?

If you keep Claude Code in one terminal and Codex in another, you probably copy plans between them, re-explain the same
rules every session and can't always tell which agent is working on what. Local Forge puts all of them in one desktop app,
along with the workflow engine, the model gateway & the memory they share. All of it runs on your own computer.

### Every agent in one place

- **Pick an engine for each chat.** Use Forge's own agent loop or a coding CLI installed on this computer: Claude Code, Codex,
  Antigravity, OpenCode, GitHub Copilot or Qwen Code. Forge finds the tools you already have and can install the rest.
- **Agents hand work to each other.** One agent asks another for a review or a second attempt through `ask_engine`, and the
  answer comes back into the same chat. Each request shows up as a card with its engine, model, steps & answer.
- **See what is happening.** A running turn shows its current step: thinking, writing a file, running a tool or waiting for the
  model. **Workbench** shows who is working and what needs you.
- **Fork from here**, **Edit & resend** & **Retry** let you try another approach without losing the thread.

### Agents that remember

- **Agents** have a role, instructions, the skills they may use & their own schedule.
- **Memory** keeps what your agents learned in earlier chats, so you stop repeating yourself.
- **Schedules** start runs and check-ins on their own, for example a report every Monday.

### From issue to pull request

- **Workflows** describe how a task moves from one agent to the next: plan, implement, review.
- A run asks you to approve the plan first. **Re-plan without changes** revises the plan without touching any code.
- You choose which repositories agents may change in **GitHub**, and you follow each run in **Runs**.

### One gateway for all your models

- Add model providers once in **Models**. Forge also finds sign-ins already on this computer.
- Every chat & engine goes through the same local gateway. When a provider fails, the next one takes over.
- Claude Code's requests go through the gateway too, so its usage is counted like the rest.

### Beyond chats

- **Browser**: agents browse in real Chrome, using only the Chrome profiles you allow in each workspace.
- **Voice & calls**: give an agent speech-to-text & text-to-speech (Voice Studio, Whisper or any OpenAI-compatible service).
  Use its **Meet** tab to bring it into a call.
- **Reader**: follow RSS, Medium, Habr, Telegram & Mattermost channels while agents work. Ask an agent about an article, or
  teach what you read to your agents.
- **Team Chat**: a shared chat with your organization.

## Would you ship this checkout?

Checkout passed every test in one browser tab. Your customer has two open.

| In your Forge chat | What you want back |
| --- | --- |
| Ask the first agent to plan the change. | Which account gets charged, when the price is locked and what happens on retry. |
| Ask Codex to challenge the plan. | A sequence of clicks that could charge the wrong account. |
| Ask the first agent to revise the plan. | A revised plan, the disputed assumption & a test that would settle it. |

## Download

Extract the ZIP before opening the app. The macOS builds are signed & notarized by Apple. After the first install the app
updates itself, and you can manage updates in **Settings → Updates**.

<!-- latest-release:begin -->
### Local Forge 0.1.0-beta.11 · beta · 2026-12-29

| Platform | Download | Launch |
| --- | --- | --- |
| macOS · Apple silicon | [Mac ARM64 ZIP](https://github.com/simple-container-com/local-forge-releases/releases/download/v0.1.0-beta.11/local-forge-darwin-arm64.zip) | Move `Local Forge.app` to Applications & open it. |
| macOS · Intel | [Mac x64 ZIP](https://github.com/simple-container-com/local-forge-releases/releases/download/v0.1.0-beta.11/local-forge-darwin-amd64.zip) | Move `Local Forge.app` to Applications & open it. |
| Windows · x64 | [Windows ZIP](https://github.com/simple-container-com/local-forge-releases/releases/download/v0.1.0-beta.11/local-forge-windows-amd64.zip) | Run `local-forge-desktop.exe`. |
| Linux · x64 | [Linux ZIP](https://github.com/simple-container-com/local-forge-releases/releases/download/v0.1.0-beta.11/local-forge-linux-amd64.zip) | Run `./install.sh` in the extracted folder. |

#### What's new in 0.1.0-beta.11

Local Forge now listens only on your computer and encrypts the credentials it stores.

##### Changed

- Local Forge accepts connections from this computer only (127.0.0.1). It also refuses requests from other sites in the browser.
- Each install generates its own keys and keeps them in the macOS Keychain, or in a file only you can read on other systems. Provider keys, sign-in tokens and the GitHub token are stored encrypted. Data from an earlier version is re-encrypted the first time you start this one.

##### Fixed

- A Claude Code turn resumed after a restart no longer ends before the answer.

[Release page](https://github.com/simple-container-com/local-forge-releases/releases/tag/v0.1.0-beta.11) · [Earlier release notes](https://github.com/simple-container-com/local-forge-releases/releases)
<!-- latest-release:end -->

<details>
<summary>Windows & Linux requirements</summary>

**Windows** uses [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). If the window opens blank, check that the Evergreen Runtime is installed.

**Linux** needs GTK 4, WebKitGTK 6.0 & libsoup 3. On Ubuntu 24.04, run the following command.

```sh
sudo apt install libgtk-4-1 libwebkitgtk-6.0-4 libsoup-3.0-0
```

</details>

## Try a review

In this example, a configured Forge model writes the plan and Codex reviews it. You don't need private code or a live checkout.

1. Open **Models**. Add a provider for the main chat. Under **Coding agent CLIs**, find **Codex** and check that it's signed in.
2. In **Settings → Workspace**, enable **CLI chat engines**. Leave local filesystem access off.
3. In **Workbench**, choose **Forge Control** as the agent, **No project**, **Forge** as the engine & **Just chat**. Paste this prompt.

```text
A buyer opens checkout for Company A. We show the price now
and look up their active company when they click Pay.

Write a short test plan. Then use ask_engine to ask Codex for an
independent review. Give it the checkout description only.
Ask it to find a failure involving two browser tabs.

Show me Codex's objection, what you changed in your plan,
and one test with an exact expected result.
If Codex is unavailable, say so. Don't simulate its answer.
Don't open a browser, edit files or make a purchase.
```

**How to check the review**

The Codex request shows up in the chat as its own card, with the model, its progress & its answer. Look for its objection and a
specific test. For example: switch to Company B in tab 2, then click Pay in Company A's checkout in tab 1. A safe outcome
pauses the purchase and asks the buyer to confirm the company before charging either account.

## Which agents can I use?

| Tool | How it fits |
| --- | --- |
| Claude Code | Run Claude Code in a chat. Its model requests go through the workspace AI gateway, so enable a compatible Anthropic provider in **Models**. |
| Codex | Chat directly or [request a review through `ask_engine`](https://github.com/simple-container-com/local-forge-releases/releases/tag/v0.1.0-beta.9). The `codex-acp` adapter uses your existing Codex sign-in. |
| Antigravity & OpenCode | Chat with either tool directly or send it a task from a Forge chat. |
| GitHub Copilot & Qwen Code | Install & sign in from **Models** to use them as chat engines. |

What you can use depends on the tools you have installed, your provider account & workspace permissions. Each provider's
terms, usage limits & charges still apply.

<details>
<summary>Claude Code works on its own, but Forge returns 422</summary>

The error reads `no provider can serve the requested Anthropic family`. Open **Models**.

- **Found on this computer** means Forge detected a profile. If it says **Not added**, use **Add** for a provider you're authorized to connect.
- Check that a compatible Anthropic provider appears under **In use** with its switch on.
- An OpenAI or Gemini provider alone can't serve a Claude Code chat in this beta.

</details>

<details>
<summary>Codex signs in but the chat fails</summary>

Forge names an outdated adapter when it finds one. If you have the older Zed adapter (`@zed-industries/codex-acp`), follow the
[current Codex ACP installation guide](https://github.com/agentclientprotocol/codex-acp). Then open a direct Codex chat and
ask it to reply with `OK` before you try a delegated review.

</details>

## Beyond code review

| What you do today | What to try in Forge |
| --- | --- |
| Re-explain your review criteria every week | Set up an agent once in **Agents**. Put shared rules in **Memory**. |
| Compare two approaches to a feature | Use **Fork from here** on a message. Explore a different approach without losing the original thread. |
| Test a signup flow as two different users | Register two Chrome profiles in **Settings → Browser**. Ask an agent to repeat the same steps in each one. |
| Turn release notes into a team brief | Add feeds to **Reader**, open an article & discuss what changed with an agent. |
| Coordinate a change across a team | Open **Runs → Workflows → New workflow**. Describe how the task moves from one agent to the next, then follow progress in **Runs**. |
| Run the same check every Monday | Open a workflow and add a schedule. See what starts on its own in **Schedules**. |

## What runs locally?

The desktop app runs the workflow engine & its database on your computer, so you don't need to deploy a server. Cloud models
still receive the prompts & context sent to them. You can also configure a compatible self-hosted provider in **Models**.

- **Network.** Local Forge accepts connections from your computer only. Each install generates its own keys, and provider keys & tokens are stored encrypted.
- **Repository access.** Use **Just chat** for a discussion. A repository workflow can edit code, push a branch & open a pull request. Check **GitHub → Repos agents may change** before starting a run.
- **Browser access.** An enabled browser can open pages. To use a signed-in Chrome profile, register it in **Settings → Browser** & allow it for the workspace. Use a test profile for your first run.
- **Beta.** Use test accounts for your first runs.

## Releases & updates

This repository hosts desktop builds & the signed update feed. It contains no application source code.

- **Release notes.** Every release comes with notes. The newest is shown under [Download](#download). The app shows them in **Settings → Updates**, and all of them are on the [releases page](https://github.com/simple-container-com/local-forge-releases/releases).
- **Channels.**

  | Channel | Manifest | Gets |
  | --- | --- | --- |
  | beta | [`channels/beta.json`](channels/beta.json) | early builds, plus every stable release |
  | stable | [`channels/stable.json`](channels/stable.json) | releases that went through beta |

- **Trust.** Each update payload's sha256 is signed with an Ed25519 key. The public half is compiled into the app, so it installs only payloads that key signed. CI publishes the manifests & the section under [Download](#download); don't edit them by hand.

[All builds](https://github.com/simple-container-com/local-forge-releases/releases) · [Forge by Simple Container](https://simple-forge.com/)
