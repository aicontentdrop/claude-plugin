# AI Content Drop for Claude

See your AI Content Drop models, your past generations and your credit balance in Claude.

The plugin bundles one connector: the AI Content Drop library server at `https://aicontentdrop.com/mcp/library`. The server is read-only. It lists and shows what your account already has, and it changes nothing. It has no tool that makes, prices or queues a video, an image or an audio clip. The plugin bundles no skills, no commands, no hooks, no agents and no scripts.

## Tools

| Tool | What it shows | Sign-in |
| --- | --- | --- |
| `list_models` | The video or image models on offer, each with the credit cost of one generation at its default settings. | No |
| `get_account` | Your remaining credits and the name of your plan. | Yes |
| `list_generations` | The videos your account already has, newest first, with status and file links. | Yes |
| `get_generation` | One video or image you already have: its status, the link to play or download it, and the credits it used. | Yes |

All four tools only read. None of them spends credits.

## Things to ask

- "Which video models cost 20 credits or fewer?"
- "How many credits do I have left?"
- "Show my last five videos."
- "Give me the download link for my latest video."

## Sign-in

`list_models` answers without an account. The other three tools read your account, so Claude asks you to sign in the first time one of them is used. Sign-in is OAuth on aicontentdrop.com. No API key is needed, and nothing asks you for one.

## What it reads and sends

- Without sign-in it reads the public model catalogue.
- After sign-in it reads your username, the name of your plan, your credit balance, and your generations: title, model, status, credits used and file links.
- It sends what a tool call needs: the type of model to list, how many generations to return, or the id of one generation. It sends nothing else from your conversation.
- It writes nothing to your account and it starts nothing.

Privacy policy: <https://aicontentdrop.com/privacy-policy>.

## What it does not do

- It makes nothing: no video, no image, no audio, and no text that is meant to become one.
- It does not price or queue a job.
- It does not show, compare or change plans, and it takes no payment. `get_account` names the page that describes plans, <https://aicontentdrop.com/plans>, and says nothing more about them.

## Every address in the plugin

- `https://aicontentdrop.com/mcp/library`: the connector, the only address the plugin calls.
- `https://aicontentdrop.com/plans`: the page about plans that `get_account` names.
- `https://aicontentdrop.com/privacy-policy`: the privacy policy.
- `https://aicontentdrop.com/support`: support.
- `https://aicontentdrop.com/terms-of-use`: the terms of use.
- `https://aicontentdrop.com`: the publisher's site.
- `https://github.com/aicontentdrop/claude-plugin`: this repository.

## Support

<support@aicontentdrop.com> or <https://aicontentdrop.com/support>. MIT licensed.
