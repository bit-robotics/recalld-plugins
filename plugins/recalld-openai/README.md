# recalld for ChatGPT and Codex (US region)

Long-term memory for ChatGPT and Codex, by [recalld](https://recalld.ai). The agent remembers your preferences, your decisions and your finished work across chats and sessions. Connect another tool to the same recalld agent and they share one memory.

This plugin is for recalld accounts in the US region. The US and EU regions are separate.

## What you get

- **Nothing to set up.** Install, sign in with your browser, done. No API key, no extra runtime.
- **Preferences that stick.** Tell it once ("always answer briefly"). It is saved as a standing rule and loaded again in later chats.
- **Two levels.** Things that are always true about how you work, and things that belong to the current project.
- **Shared between tools.** Pick the same recalld agent in each tool to share memory. Pick a different one to keep them apart.

## Before you start

You need a recalld account in the US region. Create one at [us.recalld.ai](https://us.recalld.ai). There is a free plan.

## Sign in

1. Install the plugin.
2. When asked, sign in to recalld in your browser.
3. Choose an existing agent or create a new one.

## Try it

Send these one at a time:

1. `Always answer briefly. Save this as a standing rule.`
2. `Remember for this project: we release every Tuesday at 14:00.`
3. In a new chat: `When do we release?`

The agent saves the rule and the fact, then answers the last question from memory, briefly.

## How it works

The plugin holds one skill and one connection to the recalld server. It has no hooks and runs no program on your machine.

The skill is a page of instructions. It tells the agent to:

1. Call the `memory_context` tool at the start of a task or a new topic. The tool returns your standing rules and up to 5 stored facts related to your message.
2. Follow the standing rules, and treat the stored facts as reference only.
3. Save a decision, a finding or a finished task when it happens.
4. Save a standing rule only when you state a lasting instruction in your own words.

This is an instruction to the agent, not a guarantee. If the agent seems to have skipped it, ask it to check recalld memory.

In Codex the project is named after the folder the session works in, in lowercase. In a chat with no folder the project is `chat`. The same project name in another tool is the same project.

## What is sent to recalld

- The message the agent passes to `memory_context`, up to its first 1000 characters, to search your memory. It is not saved as memory.
- The project name, or the folder path the agent passes. Only the folder's name is used and stored.
- What the agent chooses to save.

Nothing else is sent. The plugin does not read your conversation history. Sign-in happens in your browser.

How recalld handles your data is described in the [privacy policy](https://recalld.ai/legal/privacy).

## Usage and billing

Listing your rules is free. Each memory search is billed in credits, against the recalld account that owns the agent. If the account is out of credits, the rules still arrive and the agent tells you once that memory search is off.

## If something is off

| What you see | What to do |
|---|---|
| The agent does not seem to remember anything | Check that the plugin is on and signed in, then ask it to check recalld memory. |
| The agent says memory search is off | Your recalld account is out of credits. Standing rules still work. |
| Memory from another tool does not show up | Check that both tools are connected to the same recalld agent and the same region. |

## Remove

Uninstall the plugin. What is already stored stays in your recalld account until you delete it there.

## Links

- [Documentation](https://recalld.ai/docs)
- [Privacy policy](https://recalld.ai/legal/privacy)
- [Terms of service](https://recalld.ai/legal/terms)
- [Security, and how to report a vulnerability](https://recalld.ai/legal/security)
- Support: [open an issue](https://github.com/bit-robotics/recalld-plugins/issues) or write to support@recalld.ai
- Licence: MIT
