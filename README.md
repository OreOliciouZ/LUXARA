# LUXARA - A Feature-Rich Discord Bot

Welcome to **LUXARA**, a powerful, multi-purpose Discord bot designed to bring your server to life with a comprehensive economy, robust moderation, dynamic temporary voice channels, an interactive music player, and engaging community features. Built with modern discord.js and a robust database, LUXARA provides a polished and seamless experience for both administrators and community members.

[**➕ Invite LUXARA**](https://discord.com/api/oauth2/authorize?client_id=967589433828311080&permissions=8&scope=bot%20applications.commands) • [**💬 Join Support Server**](https://discord.gg/asRaJG9zCc)

---

## ✨ Features at a Glance

- **🎵 Interactive Music Player:** Stream audio from YouTube, Spotify, SoundCloud, and direct links with a live updating player panel, dedicated song-request channel, 10-button controller, loop/shuffle/volume controls, and admin-only 24/7 mode.
- **🔊 Dynamic Temporary Voice Channels:** Join-to-Create voice channels with an interactive 15-button interface panel, persistent user preferences, Knock/Waiting Mode, trust/block management, and automatic cleanup.
- **📅 Interactive Event Scheduler:** Schedule events with RSVP buttons, capacity limits & automatic waitlists, built-in & custom server templates, Host/Moderation/Target role display, DM/thread reminders, cancel DM notifications, recurring schedules, and Discord Native Server Event syncing.
- **🕒 Dynamic Discord Timestamps:** Generate copy-pasteable Discord timestamps from relative durations (`2h`, `30m`) or exact dates/times with timezone support.
- **🌍 Seamless Translation:** Auto-translate live chat in specific channels or let users translate any message instantly by reacting with a country flag! Built-in spam protection and auto-delete timers keep your chats clean.
- **💸 Deep Economy System:** Earn, save, trade, and compete on leaderboards.
- **🛍️ Rotating Item Shop:** Weekly and permanent items with passive or active effects.
- **🎮 Fun Mini-Games:** Blackjack, Coinflip, Slots, and more.
- **🛡️ Powerful Moderation Tools:** Ban, mute, warn, purge, and full logging.
- **⚙️ Server Utilities:** AutoMod control, welcome messages, tickets, polls, announcements.

---

## 🎵 Music Player Quick Start

Set up a live Music Player panel and dedicated song-request channel:

1. **Automatic One-Command Setup:**
   ```bash
   /music-setup auto
   ```
   *(Automatically creates the Music category, a locked `#🎵-music-panel` with the live 10-button player card, and `#🎶-music-requests` for song requests).*

2. **Custom Channel Setup (Optional):**
   ```bash
   /music-setup config panel-channel:#music-panel request-channel:#music-requests
   ```

3. **Playing & Controlling Music:**
   - Join a voice channel and type any **song name** or **URL** (YouTube, Spotify, SoundCloud, or direct link) in `#🎶-music-requests`, click **Add Song**, or run `/music play`.
   - Use the live panel buttons to control **Previous**, **Play/Pause**, **Skip**, **Stop**, **Add Song**, **Loop**, **Shuffle**, **Volume**, **Queue**, and **24/7 Mode** *(Administrators only)*.

4. **One-Command Removal:**
   ```bash
   /music-setup disable delete-channels:True
   ```
   *(Stops any active player and removes the panel channel, request channel, and category).*

---

## 🔊 Temporary Voice Channels Quick Start

Set up automated temporary voice channels and an interactive control panel:

1. **Automatic One-Command Setup:**
   ```bash
   /voice-setup auto
   ```
   *(Automatically generates the voice category, the Join-to-Create hub channel, and the locked `#voice-interface` channel with the 15-button control grid).*

2. **Custom Channel Setup (Optional):**
   ```bash
   /voice-setup config creator-channel:#join-to-create category:Category interface-channel:#voice-controls
   ```

3. **Room Controls for Users:**
   - Joining the **`➕ Join to Create`** channel instantly creates a private voice channel and moves the user into it.
   - Channel owners can manage their room via the buttons in the interface channel or with `/voice` commands (`/voice name`, `/voice limit`, `/voice lock`, `/voice unlock`, `/voice transfer`, etc.).
   - Users not currently in a room can request entry to locked rooms using `/voice knock` or the interface's **Waiting** button.
   - When everyone leaves a temporary voice channel, it is automatically deleted.

4. **One-Command Removal:**
   ```bash
   /voice-setup disable delete-channels:True
   ```
   *(Disables the system and removes the Join-to-Create channel, interface channel, active temp rooms, and category).*

---

## 🚀 AutoMod Quick Start

Set up Discord’s AutoMod using LUXARA’s commands:

1. **Set a Mod Log Channel:**

   ```bash
   /config-logs set-channel channel:#mod-log
   ```

2. **Enable Rules & Actions:**
   - **Block words:**  
     ```bash
     /automod keyword add word:badword1,badword2
     ```
   - **Enable preset (e.g., profanity):**
     ```bash
     /automod preset toggle rule:Profanity enabled:true
     ```
   - **Timeout on rule break:**
     ```bash
     /automod set-timeout rule:Keyword duration:5
     ```

---

## 🌍 Translation Quick Start

Set up automatic and reaction-based translations:

1. **Enable Auto-Translation (Live chat):**
   ```bash
   /translate-config add-channel channel:#international
   ```
2. **Enable Reaction-Translation (Flags):**
   ```bash
   /translate-config global-reactions status:True
   ```
   *(Users can now react to ANY message with a flag like 🇺🇸, 🇪🇸, or 🇯🇵, and LUXARA will translate it instantly!)*
   
3. **Set a Translation Log Channel (Optional):**
   ```bash
   /translate-config set-log-channel channel:#translation-logs
   ```

4. **Set an Auto-Delete Timer (Keep chats clean!):**
   ```bash
   /translate-config remove-after seconds:60
   ```
   *(Translated messages will automatically delete themselves after the set time).*

---

## 📅 Event Scheduler & Timestamps Quick Start

Organize community events and share dynamic times across all timezones:

1. **Configure Server Event Settings (Admins, Optional):**
   ```bash
   /event config
   ```
   - Set **Allowed Creator Roles**, **Moderation / Manager Roles** (displayed under Host and able to manage events), **Default Channel**, a custom **Target Role Label** (e.g., `Players`, `Team`, `Members`), and toggle **Discord Native Event Sync**.

2. **Create Custom RSVP Templates (Admins, Optional):**
   ```bash
   /event template create
   ```
   - Build reusable button presets (e.g., `🛡️ | Tank | yes`, `💚 | Healer | yes`, `❌ | Out | no`).

3. **Set Your Timezone (Optional — defaults to CET / UTC+1):**
   ```bash
   /event timezone offset:CET scope:Personal
   ```

4. **Create an Event:**
   ```bash
   /event create
   ```
   - Fill out the popup form (Title, Start Time like `25.12.2026 20:30` or `2h`, optional Duration, Max Attendees, and Description).
   - Pick a **Channel**, optional **Target Roles** (displayed cleanly under Moderation without pinging), **RSVP Template**, **Reminder**, **Repeat Schedule**, and **Auto-Thread**, then click **🚀 Publish Event**.

5. **Generate Copy-Paste Timestamps for Announcements:**
   ```bash
   /timestamp in duration:2h
   ```
   or for an exact date/time:
   ```bash
   /timestamp exact time:25.12.2026 20:30
   ```

---

## 📚 Command Overview

> **Legend:**  
> `<argument>` = Required • `[argument]` = Optional  
> 🛠 = Admin/Mod only • 🧪 = Developer only  

---

### 🎵 Music

| Command | Description | Usage | Required Permission |
|--------|-------------|-------|---------------------|
| `/music loop` | Set loop mode (Off / Track / Queue) | `/music loop <mode>` | None |
| `/music nowplaying` | Show currently playing track & progress bar | `/music nowplaying` | None |
| `/music pause` | Pause or resume playback | `/music pause` | None |
| `/music play` | Play a song or playlist | `/music play <query>` | None |
| `/music previous` | Play the previous track | `/music previous` | None |
| `/music queue` | View upcoming songs in the queue | `/music queue` | None |
| `/music shuffle` | Shuffle upcoming songs in the queue | `/music shuffle` | None |
| `/music skip` | Skip the current song | `/music skip` | None |
| `/music stop` | Stop playback and clear the queue | `/music stop` | None |
| `/music volume` | Set playback volume (1-100) | `/music volume <level>` | None |
| `/music-setup` | Setup or disable the music channels & panel | `/music-setup <auto/config/panel/disable>` | Administrator 🛠 |

---

### 🔊 Voice Channels

| Command | Description | Usage | Required Permission |
|--------|-------------|-------|---------------------|
| `/voice claim` | Claim ownership of an empty temporary voice channel | `/voice claim` | None |
| `/voice delete` | Delete your current temporary voice channel | `/voice delete` | Channel Owner / Admin |
| `/voice knock` | Request to join a room with Knock Mode active | `/voice knock` | None |
| `/voice limit` | Set max users allowed in your temporary channel | `/voice limit <0-99>` | Channel Owner / Admin |
| `/voice lock` | Lock your temporary channel so only trusted users can join | `/voice lock` | Channel Owner / Admin |
| `/voice name` | Rename your temporary voice channel | `/voice name <name>` | Channel Owner / Admin |
| `/voice reset-preset` | Reset your saved room name, limit, and trusted users | `/voice reset-preset` | None |
| `/voice transfer` | Transfer room ownership to another user inside | `/voice transfer <user>` | Channel Owner / Admin |
| `/voice unlock` | Unlock your temporary voice channel | `/voice unlock` | Channel Owner / Admin |
| `/voice-setup` | Setup or disable the temporary voice system | `/voice-setup <auto/config/panel/disable>` | Administrator 🛠 |

---

### 💸 Economy

| Command | Description | Usage |
|--------|-------------|-------|
| `/balance` | View user balance | `/balance [user]` |
| `/daily` | Claim daily reward | `/daily` |
| `/deposit` | Deposit to bank | `/deposit <amount>` |
| `/gift` | Gift item to user | `/gift <user> <item> <quantity>` |
| `/inventory` | View inventory | `/inventory [user]` |
| `/leaderboard` | View server top users | `/leaderboard` |
| `/pay` | Pay another user | `/pay <user> <amount>` |
| `/profile` | Show profile card | `/profile [user]` |
| `/shop` | View and buy items | `/shop` |
| `/use` | Use an item | `/use <item>` |
| `/withdraw` | Withdraw from bank | `/withdraw <amount>` |
| `/work` | Work for rewards | `/work` |
| `/crime` | Attempt a risky crime | `/crime` |
| `/rob` | Steal from another user | `/rob <target>` |

---

### 🎮 Fun & Games

| Command | Description | Usage |
|--------|-------------|-------|
| `/8ball` | Ask the magic 8-ball | `/8ball <question>` |
| `/avatar` | Show user avatar | `/avatar [user]` |
| `/blackjack` | Play blackjack | `/blackjack <bet>` |
| `/coinflip` | Flip a coin | `/coinflip <bet> <choice>` |
| `/joke` | Get a random joke | `/joke` |
| `/meme` | Fetch a meme from Reddit | `/meme` |
| `/slots` | Spin the slot machine | `/slots <bet>` |

---

### 🛡️ Moderation 🛠

| Command | Description | Usage | Required Permission |
|--------|-------------|-------|---------------------|
| `/ban` | Ban a user | `/ban <target> [reason]` | Ban Members |
| `/kick` | Kick a user | `/kick <target> [reason]` | Kick Members |
| `/mute` | Timeout a user | `/mute <target> <duration> [reason]` | Moderate Members |
| `/purge` | Delete messages | `/purge <amount> [user]` | Manage Messages |
| `/unmute` | Remove timeout | `/unmute <target>` | Moderate Members |
| `/warn` | Warn a user | `/warn <target> <reason>` | Manage Messages |
| `/warned` | View user warnings | `/warned [user]` | Manage Messages |

---

### ⚙️ Admin & Utility 🛠

| Command | Description | Usage | Required Permission |
|--------|-------------|-------|---------------------|
| `/announcement` | Send a styled announcement | `/announcement <title> <message> [channel] [mention]` | Manage Guild |
| `/automod` | Manage AutoMod rules | See subcommands | Manage Guild |
| `/config-events` | Setup welcome/goodbye messages | `/config-events <welcome/goodbye> <set/disable>` | Administrator |
| `/config-logs` | Set mod log channel | `/config-logs <set-channel/disable>` | Administrator |
| `/event` | Schedule & manage interactive events | `/event <create/list/cancel/timezone/config/template>` | None (Admin for `config`/`template`) |
| `/help` | Show all commands | `/help` | None |
| `/poll` | Create a poll | `/poll <topic> <option1> <option2>...` | Manage Messages |
| `/say` | Make the bot say something | `/say <message> [channel]` | Manage Messages |
| `/serverinfo` | Show server info | `/serverinfo` | None |
| `/ticket-setup` | Configure ticket system | `/ticket-setup <config/panel>` | Administrator |
| `/timestamp` | Generate dynamic Discord timestamps | `/timestamp <in/exact> <duration/time> [timezone]` | None |
| `/translate-config` | Setup auto & reaction translation | `/translate-config <subcommand>` | Manage Guild |
| `/userinfo` | Show user info | `/userinfo [user]` | None |

---

### 🧪 Developer-Only Commands

| Command | Description | Usage | Required Permission |
|--------|-------------|-------|---------------------|
| `/adjust-balance` | Modify user currency | `/adjust-balance <user> <type> <action> <amount>` | Administrator |
| `/adjust-items` | Add/remove user items | `/adjust-items <user> <action> <item> <quantity>` | Administrator |
| `/adjust-stats` | Modify user XP/level | `/adjust-stats <user> <stat> <value>` | Administrator |
| `/giveaway` | Start a giveaway | `/giveaway <duration> <prize> [winners]` | Manage Guild |

> ⚠️ These commands are intended for bot developers and may be restricted to dev environments.

---

## ⚖️ Legal

By using **LUXARA**, you agree to our [Terms of Service](https://github.com/OreOliciouZ/MSBot/blob/main/ToS.md) and [Privacy Policy](https://github.com/OreOliciouZ/MSBot/blob/main/PP.md).

---

**Made with ❤️ by [`oreoliciouz`](https://github.com/OreOliciouZ)**
