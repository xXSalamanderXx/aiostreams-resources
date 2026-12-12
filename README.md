# Salamander: AIOStreams Formatter

A clean, modern, easy-to-read formatter that shows what a stream is before you press play. It has a compact header for a quick scan and a detailed, icon-led description underneath. HDR/DV tags and SEL scores appear up front, so the best stream is easy to pick.

## The title at a glance.

The title holds the most essential information in one clean line:

- **Status icons:** ☁️ marks library items, and 🛡️ or ⚡️ shows whether the stream is proxied.
- **Resolution badges:** 🔥 4K, ✨ 1440p, 🚀 1080p, 💿 720p, with 💩 for low-quality 480p and below and ❓ for unknown.
- **Visual tags:** HDR, DV and similar tags sit next to the resolution.
- **File size and service:** the size and full service tag.

## The description is spaced out cleanly and easy to read.

Each stream's description is split into short icon-led lines:

- **Quality:** 🎥 source (WEB-DL, BluRay, Remux), 💿 encode, and 📦 size.
- **Audio:** 🎧 audio formats (such as DD+) and 🔊 channel layout (such as 5.1).
- **Languages:** 📣 compact small-caps tags like ᴇɴɢ, ᴊᴀᴘ, ᴍᴜʟᴛɪ, ᴅᴜᴏ and ᴅᴜʙ, which stay short even on multi-language releases.
- **Bitrate:** 👾 shown in Mbps, so you can compare files of the same resolution.
- **Release info:** 🏷️ release group and 📡 indexer.
- **Cached status:** ✅ Cached or ⏳ Uncached
- **Source type:** ☁️ Debrid, 📰 Usenet, ⚠️ P2P, 💻 Web Link, ▶️ YouTube, or 📺 Live, plus the service and addon name.
- **Title and episode:** 🎟️ title and year, with ⬆️ season and ➡️ episode, for example `S02 E05`.
- **Messages:** 🗃️ any stream message from the addon.

## Cut and edition detection.

Salamander reads the filename and flags special versions:

- ✨ Remux and BluRay Remux
- ⏩ Extended, 🎭 Theatrical, ⭐ Director's Cut
- 💎 Ultimate, 🔀 Alternate, 🔄 Redux, ⭐ Complete
- 🎁 Special, 🎉 Anniversary, 🎖️ Collector's
- ⭐ Remastered and Regraded
- 🚫 Unrated, 🔞 Uncensored
- 🧪 Workprint, 👀 Preview, 🏆 Festival, ⭐ Superfan

## Why use it?

- Fast to scan, with the important facts in the header.
- Shows more than most formatters, including cuts, proxy status, indexer and bitrate.
- Compact, consistent icons keep the layout tidy.
- Missing fields are hidden, so there are no empty labels.
- Updates from its source file on Github.
