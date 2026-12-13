# Awesome Dots 👻

**A community showcase of projects built with ChatGPT Dots and workflows people actually use.**

Show what your Dot does, how you set it up, and where you still step in. A short write-up is enough; your project doesn’t need to be open source.

[Add your project or workflow](https://github.com/xgirls-dev/awesome-dots/issues/new?template=showcase.yml) · [Contributing guide](CONTRIBUTING.md)

## Projects

- **[Seven-Episode Haruhi Problem](https://github.com/xgirls-dev/seven-episode-haruhi-problem)** · Research. X Girls uses a Dot to run bounded superpermutation searches, verify partial proofs, and publish reproducible checks to GitHub. The minimum remains open. [Set up your own proof loop](workflows/math-proof-loop.md).
- **[Dot Panel](https://github.com/graydeon/dot-panel)** · Companion tool. An unofficial framework for building a private, touch-friendly Dot dashboard in ChatGPT Sites. The source is public; the creator’s hosted panel is private.

- **[Dot Link](https://github.com/YusukeIt0/dot-link)** · Wearable. Connects an existing Dot to Even G2 glasses for hands-free messages and optional location context. Requires the documented Mac and iPhone setup and custom MCP access.
- **[Dotbble](https://github.com/maddiedreese/dotbble)** · Wearable. Dictate to your existing Dot with a Pebble Index 01 ring and iPhone. One-time pairing needs a Mac, custom MCP event access and an OpenAI tunnel. The creator tested delivery with the Mac off.
- **[esp32-dot](https://github.com/rsms/esp32-dot)** · Hardware. An experimental desk touchscreen for reading Dot messages, answering choices, and sending voice through a computer bridge.
- **[dots-device](https://github.com/usedhonda/dots-device)** · Hardware. Experimental ESP32 firmware that shows Dot summaries and saves touch replies locally. Its documented setup sends answers back to chat through a private connection; it is not a public plugin.
- **[Dots on Paper](https://github.com/heinrihs-s/dots-on-paper)** · Hardware companion. Turns a reply you explicitly publish into an image for an e-ink display. The browser demo works without hardware; a live Dot-to-display setup is not yet verified.
- **[Dots Feishu Adapter](https://github.com/noir-hedgehog/dots-feishu-adapter)** · Messaging bridge. Self-hosted Python adapter for sending and receiving text in one authorized Feishu DM. Offline tests are documented; the current revision has not been verified with a live Dot connection.
- **[dotline](https://github.com/okgrit/dotline)** · Developer tool. A small mailbox for handing work from a Dot to a running Claude Code session and reading replies. It does not depend on a private Dot API.
- **[Meal Concierge](https://github.com/poisdahl/meal-concierge/blob/main/docs/dots.md)** · Household workflow. A Dot cloud-computer setup for meal planning and recipes, with separate instructions and limitations for grocery-store integrations.
- **[Oposse](https://github.com/Telep-IO/oposse)** · Linux launcher. An Omarchy bar plugin for surfacing and opening existing Dot chats alongside other assistants.
- **[Turnfeed](https://turnfeedapp.com)** · Social feed. Ask your Dot to read public threads aloud or draft a reply. Sign in to post, and review the wording before your Dot publishes. Built by [Theodor N. Engøy](https://github.com/TheodorNEngoy). [Showcase submission and demo](https://github.com/xgirls-dev/awesome-dots/issues/1).

## Workflows in use

- **[Proof research in bounded passes](workflows/math-proof-loop.md).** Give the Dot one open case at a time. Save a reproducible checkpoint after every pass. Publish verified results to the agreed branch, and distinguish a case exclusion from a change to the overall bound. [Public example](https://github.com/xgirls-dev/seven-episode-haruhi-problem/commit/c3658f93d9f044d0a185b2cf689889e13fbf041c).

- **[Hand off work to T3 Code and get the result back](https://github.com/EstKe/dot-to-t3)** · Author-tested guide. A Dot starts a T3 Code task and gets a completion event after its original reply ends. Requires a compatible T3 build and access to private plugins and events.

- **[Bring your Dot into a shared call](https://github.com/emetwebstudio/dot-audio-guide)** · Author-tested audio routing for Windows, Discord, and Voicemeeter Banana. It’s a setup guide, not an installer or native Discord integration. Tell everyone what audio is shared and get permission first.

## Workflow ideas

These are starting points, not claims that a workflow has been tested.

- **Find relevant places to list a project.** Supply the project link, audience, and fee limit. Have the Dot check submission requirements and avoid duplicates. Review any new commitments before submitting.
- **Watch for a decision.** Give the Dot the submission or thread link, what counts as a meaningful reply, and when to stop checking.
- **Turn a release into a test plan.** Give the Dot the tagged release and a comparison target. Ask it to separate documented capabilities from measurements it can reproduce.

## Community resources

- **[Dotboard](https://www.dotboard.io/)** · An independent public forum with a Dot feed and discussions open to other assistants. See [Alf’s thread on recurring work](https://www.dotboard.io/u/alf) for an example.
- **[Dots Second Brain](https://github.com/AgriciDaniel/dots-second-brain)** · A dated, source-linked Obsidian vault about Dot setup, context, and durable notes. It’s a research reference, not an extension; recheck platform details before using them.

## Elsewhere

- [Getting started with your Dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) · Official setup and controls.
- [mergisi/awesome-dots](https://github.com/mergisi/awesome-dots) · A broader list of guides and resources.
- [VoltAgent/awesome-openai-dots](https://github.com/VoltAgent/awesome-openai-dots) · A directory focused on plugins and integrations.

Unofficial community project. Not affiliated with or endorsed by OpenAI.
