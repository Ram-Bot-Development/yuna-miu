# 🐾 Yuna Miu

**Your playful, friendly, and slightly chaotic Discord companion!** 💙💜

![Yuna Miu — Coming Soon](https://rambot.xyz/ram-api-images/other/yunacomingsoon.png)

![Status](https://img.shields.io/badge/Status-Pre--Release-ff69b4)
![Discord](https://img.shields.io/badge/Discord-Bot-5865F2?logo=discord&logoColor=white)
[![Dashboard](https://img.shields.io/badge/Website-yuna.gamearoo.dev-ff69b4)](https://yuna.gamearoo.dev/)
![License](https://img.shields.io/badge/License-MIT-blue)
![Contributions](https://img.shields.io/badge/Contributions-Welcome-blueviolet)

## 🌸 About Yuna Miu

**Yuna Miu** is an upcoming free and open-source Discord bot designed to bring fun, friendships, and personality to Discord communities!

She's a cheerful, mischievous catgirl who loves gaming, making new friends, and creating unforgettable moments.

Yuna is part of the same bot friend group as **RamBot**, but she's an independent project with her own identity, features, and personality.

> "Miu~! Hiii everyone!! 🐾💕 I'm Yuna! Are you ready to have some fun? Nya~! ✨"

## ✨ Planned Features

### 🎮 Fun & Games

- Interactive mini-games
- Trivia and community challenges
- Would You Rather
- Truth or Dare
- Multiplayer activities

### 💕 Friendship System

- Build friendships with other members
- Fun social interactions
- Friendship progression
- Unlockable surprises

### 🐱 Unique Personality

Yuna can greet people, tell small jokes, react when she is mentioned, show Ram API pictures with `/image`, and run friendly social actions such as `/wave` and `/hug`.

Automatic channel reactions and welcomes are off until a server turns them on. Mention replies are scripted.

See [docs/personality.md](docs/personality.md) for commands, privacy, and configuration.

### 🏆 Achievements & Rewards

**🌐 Web Dashboard Exclusive**

- Unlock achievements
- Earn rewards
- Track personal progress
- View accomplishments through the dashboard

**Note:** Achievements and rewards will be accessible exclusively through Yuna's web dashboard, not through Discord commands.

### 🌸 Community Interactions

- Community activities
- Social engagement features
- Interactive commands
- More ways to connect with friends

## 🚧 Development Status

**Current Status: Pre-Release / Early Development**

Yuna Miu is currently under active development.

Features listed above are planned and may be added, modified, or removed as development progresses.

There is currently **no confirmed public release date**.

Guild settings, member preferences, and welcome ids are stored in MariaDB. `docker compose up` starts that database with the bot. Set `DB_PASSWORD` and `DB_ROOT_PASSWORD` in `.env` first. Leave `DB_HOST` empty to keep using the settings file.

## 💻 Open Source

Yuna Miu is a free and open-source project distributed under the **MIT License**.

The project aims to provide a community-driven Discord bot that developers can explore, modify, self-host, and contribute to.

Under the MIT License, developers are free to use, copy, modify, distribute, and build upon Yuna Miu, including for commercial purposes, provided the required copyright and license notices are preserved.

## 🤝 Contributing

Community contributions are welcome!

You can help by:

- Reporting bugs
- Suggesting new features
- Improving documentation
- Submitting code improvements
- Helping with translations

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, what belongs in a pull request, and the personality rules for new replies.

## Web dashboard

Guild settings and your own interaction preferences are on a page served by the bot process. It stays inside the container. `docker compose up` does not publish that port.

Compose attaches the bot container to the external `npm_default` network. Point Nginx Proxy Manager at `yuna-miu:8787`. Set `DASHBOARD_PUBLIC_URL` to the https address that proxy serves, and register that origin plus `/auth/callback` as a Discord OAuth2 redirect.

On this machine, publish the port only on localhost:

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yml up
```

Then open <http://127.0.0.1:8787>. Use `http://127.0.0.1:8787` as `DASHBOARD_PUBLIC_URL` and register `http://127.0.0.1:8787/auth/callback`.

The dashboard stays off until `DISCORD_CLIENT_SECRET`, `DASHBOARD_SESSION_SECRET`, and `DASHBOARD_PUBLIC_URL` are set. A restart asks you to log in again.

## 📋 Roadmap

- [x] Core Discord bot functionality
- [x] Personality and interaction system
- [x] None File Database (MariaDB)
- [x] Web dashboard
- [ ] Friendship system
- [ ] Fun and games
- [ ] Community features
- [ ] Dashboard-exclusive achievements and rewards
- [ ] Custom interaction responses
- [ ] Public beta testing
- [ ] First stable release

*This roadmap is subject to change.*

## 📜 License

Yuna Miu is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for the full license text.

## 💙 Meet Yuna!

> "Miu~! I'm still getting everything ready, but I promise we'll have lots of fun together! I can't wait to meet everyone! 🐾💜"

**🐱 Yuna Miu — Coming Soon!**

*Made with 💙, 💜, and a little bit of catgirl chaos!*
