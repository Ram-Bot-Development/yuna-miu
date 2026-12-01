# Contributing to Yuna Miu

Thanks for wanting to help. Yuna Miu is a pre-release Discord bot. The [roadmap](README.md#roadmap) is the list of what is planned. A pull request that adds a roadmap feature early is welcome when it matches the behavior already described in [docs/personality.md](docs/personality.md).

Questions, bugs, and ideas go in [GitHub issues](https://github.com/Ram-Bot-Development/yuna-miu/issues).

## Ways to help

- Report a bug with the command or page you used, what you expected, and what happened.
- Suggest a feature that fits the roadmap.
- Fix a bug or improve docs.
- Add or adjust tests.
- Suggest wording for Yuna's scripted lines.

There is no translation catalog yet. Open an issue before sending a translation pull request so the file layout can be agreed first.

## Set up

You need Node.js 24.17 or newer.

```bash
git clone https://github.com/Ram-Bot-Development/yuna-miu.git
cd yuna-miu
npm ci
copy .env.example .env
```

On macOS and Linux, use `cp .env.example .env`. Fill in `.env` on your machine. Never commit `.env`, tokens, or passwords.

Leave `DB_HOST` empty to store guild settings in `DATA_DIR/settings.json`. Set `DB_HOST` only when you are running MariaDB yourself.

```bash
npm run dev
```

`npm run dev` starts the bot with `tsx` and reloads when `src/` changes. `npm run deploy` registers slash commands without staying online. Docker Compose is the other way to run her: set `DB_PASSWORD` and `DB_ROOT_PASSWORD`, then `docker compose up`. That starts MariaDB on the Compose network and does not publish the database port.

The dashboard is optional. It stays off until `DISCORD_CLIENT_SECRET`, `DASHBOARD_SESSION_SECRET`, and `DASHBOARD_PUBLIC_URL` are set. For a local page, use:

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yml up
```

That publishes the dashboard on `127.0.0.1:8787` only. Register `http://127.0.0.1:8787/auth/callback` as a Discord OAuth2 redirect while you are developing it.

## Where the code lives

| Path | What it is |
|---|---|
| `src/commands/` | Slash commands |
| `src/events/` | Discord gateway events |
| `src/interactions/` | Decisions for mentions, welcomes, and social actions |
| `src/personality/` | Moods, scripted lines, and outgoing-text safety |
| `src/config/` | Guild settings and member preferences |
| `src/store/` | MariaDB, the settings file, and the in-memory copy |
| `src/dashboard/` | The web dashboard served by the same process |
| `src/images/` | Ram API and fallback pictures |
| `test/` | Node's built-in test runner |

New behavior should go through the existing planning functions in `src/interactions/` instead of a one-off branch in an event handler. Guild and member changes go through `PersonalityRuntime` so the file store and MariaDB stay in step.

## Personality and safety

Read [docs/personality.md](docs/personality.md) before changing replies.

- Mention replies, jokes, and welcomes are scripted. Do not send a mention, a welcome, or a channel message to a model.
- Yuna is a fictional bot. Lines should not claim she is a person, that she has a private life, or that she can replace a friend or a counselor.
- Serious or crisis-shaped messages stay on the fixed script. Do not add a cheerful joke to that path.
- Social actions are one command. They do not create a friendship, a relationship, or ongoing consent.
- An empty channel list means nowhere, not every channel.
- Outgoing text must keep the existing protections: no `@everyone`, `@here`, or role pings from these replies.
- Do not store message text, tokens, or API keys. Settings storage is limited to switches, ids, and preference flags.

If a change adds a command, a switch, or a stored field, update `docs/personality.md` in the same pull request.

## Dashboard

The dashboard runs inside the bot process. Do not add a second service, a separate frontend dev server, or a host port to `docker-compose.yml`. Local access stays in `docker-compose.local.yml`, bound to `127.0.0.1`.

Server managers can change the same settings as `/yuna settings`. Members can change the same preferences as `/yuna preferences`. A save has to check Manage Server again and that the bot is in that guild. Keep form field names stable, or update `src/dashboard/form.ts` and its tests together.

## Code style

The project is TypeScript ESM with strict compiler options, including unused locals and unused parameters. Match the style of the file you are editing. Prefer small functions and the types that already exist.

Do not add a dependency for something the standard library already does. Node 24 is the runtime, so `fetch` and `node:http` are available.

Do not bump `package.json` `"version"` in a feature or fix pull request. A maintainer changes the version when cutting a release.

## Checks

Run both before you open a pull request:

```bash
npm run typecheck
npm test
```

Add or update a test when you change a decision, a form parser, a permission check, or stored data. Tests live in `test/` and use `node:test` plus `node:assert/strict`. They should not call Discord, MariaDB, or the Ram API. Use the fakes already in the suite.

`npm run build` is what the Docker image runs. If typecheck passes, the build compiles the same `src/` tree.

## Pull requests

- One change per pull request when you can.
- Describe what changed and why.
- Say how you tested it. If you could not run the bot, say which commands you ran instead.
- Leave secrets, `.env`, and local data out of the diff.
- Keep the MIT license notice in place. The license is in [LICENSE](LICENSE).

A maintainer may ask for a smaller diff or a test before merging. That is normal for this repository.
