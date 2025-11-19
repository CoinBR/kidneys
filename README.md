# Kidneys 🎮

### 🧪 The "Why" (Read this first)
**This is a personal playground.**
I built Kidneys primarily to experiment with funky code styles, functional programming patterns, and architectural ideas I don't always get to use in production apps. If you look at the code and think *"why did he do it like that?"* — the answer is probably *"4FUN".*

### 🎮 Where It's Used
Kidneys is the backbone of our gaming group, primarily for organizing matches in **Counter-Strike 2**. It helps us keep things fair and fun.

You are more than invited to join us! We are a very receptive and friendly community, though most of our group primarily speaks Portuguese. Hop into our community at: [https://dtox.com.br/](https://dtox.com.br/)

### ⚡ What It Does
Kidneys is a bridge between our Discord gaming community and WhatsApp, automating the chaos of organizing matches.

*   **🎭 Auto-Toxicity & Ranking:**
    *   Analyzes player nicknames (e.g., `[7] Nickname 🟡❌`) to automatically assign **Rank** and **Toxicity** roles.
    *   New players get auto-assigned a default "Toxicity Level" upon joining.
*   **⚖️ Smart Matchmaking:**
    *   When a specific voice channel hits 10 players, the bot calculates the fairest possible teams based on player ranks.
    *   Respects **Parties** (players tagged with the same party tag `[P1]`, `[P2]`) so friends stay on the same team.
*   **📱 WhatsApp "Agenda" Bot:**
    *   Monitors Discord voice channels in real-time.
    *   Sends a formatted "Who is Online" list to our WhatsApp group so people know when to hop on.
*   **📋 Live Lineups:**
    *   Tracks specific roles (prefixed with `dtox.`) and publishes a live list of who is in which lineup to a text channel.

### 🛠️ Tech Stack
*   **Runtime:** [Bun](https://bun.sh) (because speed)
*   **Discord:** `discord.js`
*   **WhatsApp:** `whatsapp-web.js` (running via Puppeteer)
*   **Container:** Docker & Docker Compose

### 🚀 How to Run
1.  Clone it.
2.  Copy `.env.sample` to `.env` and add your tokens.
3.  Fire it up:
    ```bash
    ./run.sh up
    # or
    docker compose up -d
    ```

## 🍴 Contributing
Contributions to Kidneys are welcome! If you have suggestions for improvements or have found a bug, please open an issue or submit a pull request.
