# Antigravity

Choose **Set up** on Welcome or enable **Settings → Providers → Antigravity**. Use `agy` 1.5.1+ on the host or install the managed runtime (allow 1.25 GiB free). Choose **Sign in** and complete browser sign-in. For a remote host paste Google's completion code or full URL into T3 Code. Use **Command** to pin an executable and update custom installations manually.

## Sign-in methods

Choose **Sign-in method** in the Antigravity instance settings:

| Method                         | Credentials                                                             |
| ------------------------------ | ----------------------------------------------------------------------- |
| **Google account**             | Personal Google browser sign-in                                         |
| **Gemini Enterprise**          | Browser sign-in, GCP project, and GCP location                          |
| **Gemini API key**             | API key (no browser required)                                           |
| **Agent Platform / Vertex AI** | API key, or GCP project + location with Application Default Credentials |

API keys are stored outside `settings.json`, and ambient `GEMINI_API_KEY` / Google env vars do not override the instance's configured method.

## Skills and attachments

Project skills load from `.gemini/skills`, `.agents/skills` then `.agent/skills`. Global skills live in `~/.gemini/config/skills` or `~/.gemini/antigravity-cli/skills`. When `~/.gemini/config/mcp_config.json` lists servers, another available provider handles titles and commit messages.

Supported Gemini models take video directly. Audio requires a compatible runtime and up to 20 MiB per file. Images, documents and audio share 50 MiB per message. Other files pass by path.

For native `/goal`, **Stop** interrupts work. Tell Antigravity to drop the goal before starting another task.

## Use your own config folder

By default each instance gets a private folder with only your global skills, rules and MCP servers from `~/.gemini`. To also use hooks, plugins and other configuration, or a different setup per instance, set **Config folder** in the instance settings. Use `~/.gemini` for your existing setup or any other folder for a separate one.

- Antigravity reads global configuration only from that folder, at the same paths as in `~/.gemini`. Its permission rules apply too, so Antigravity can run what they allow without asking.
- T3 Code creates a missing folder and keeps existing configuration and permissions. It only sets the sign-in method, and any Google Cloud project and region you enter, in `antigravity-acp/settings.json`.
- Sign in once from T3 Code after you set the folder. Sign-in and history stay in its `antigravity-acp` directory, apart from the terminal CLI's sign-in. Instances with the same folder and sign-in method share that sign-in, so signing out of one signs out the others.
- Usage counts only if every instance that uses the folder has usage access.
- Another available provider handles titles and commit messages.
- Changing the folder moves nothing. Existing threads continue in a new session with their history.

## Multiple accounts and removal

Add a separate Antigravity instance in **Settings → Providers** for each Google account (runtimes are shared on disk).

| Action                              | Effect                                                                  |
| ----------------------------------- | ----------------------------------------------------------------------- |
| **Disable**                         | Stops sessions; keeps saved login and history.                          |
| **Sign out** (or `/logout` in chat) | Stops sessions and removes saved login; keeps history.                  |
| **Remove downloaded runtime**       | Deletes shared runtime after instances are disabled; keeps credentials. |

## Usage and troubleshooting

For **Usage → Limits** enable [usage access](./usage.md) with a Google sign-in and Antigravity 1.5.22+. Refresh provider status after updates. Check [account plans](https://antigravity.google/docs/plans) for subscription errors.
