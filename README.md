# <p align=center> [999 Music Player](https://lljw.homieshouse.net) 
![Preview of Website](https://i.imgur.com/ud1qwO3.png) </center>

A custom, responsive web-based music player featuring real-time listener statistics, global leaderboards, and Discord authentication. The application is built as a Single Page Application (SPA) offering a seamless "app-like" experience, deeply integrated with the [999Bot ecosystem](https://github.com/HomiesHouse/999Bot-PUBLIC).

## 🎵 Features

### 🎧 Core Player
* **Full Audio Control**: Play, pause, skip, previous, and "time travel" (skip forward/back 10s).
* **Secure Streaming**: Audio is delivered via signed, ephemeral URLs (HMAC-SHA256) bound to the user's IP address to prevent hotlinking and unauthorized downloads.
* **Advanced Playlist Management**:
    * Fuzzy search for songs (powered by `Fuse.js`).
    * Shuffle functionality.
    * Local state persistence (volume, current song, shuffle status saved on refresh).
* **Media Session Integration**: Supports native OS media controls (play/pause/seek from lock screen or keyboard).

### 👥 Social & Competitive (Unified Ecosystem)
The website operates on a **unified database** with the 999 Discord Bot, meaning stats are cross-platform.

* **Real-Time Sync**: Listener counts reflect users currently active on **both** the website and in Discord voice channels.
* **Leaderboards**:
    * **Top Listeners**: Global rankings based on "XP" and songs finished.
    * **Most Played Songs**: Aggregate play counts from all sources.
    * **Live Status**: See who is listening right now, whether they are on the Web or in a specific Discord Server.
* **XP & Progression**:
    * Web listeners earn XP and play credits just like Discord users.
    * **Anti-Abuse**: A custom heartbeat system enforces the song has been listened to before a song counts as "played" or awards XP.
* **Discord Integration**: OAuth2 login links your web activity to your Discord ID, ensuring your history and stats are saved to your global profile.
