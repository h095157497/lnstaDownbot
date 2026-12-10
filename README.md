# lnstaDownbot — Telegram Downloader Bot (@lnstaDownbot)

> **Free Telegram bot that downloads Instagram posts, Reels and carousels (no watermark), TikTok videos (no watermark), Pinterest pins, and Google Play app links as APK files.** Copy a link, paste it in the chat, get the file in seconds — no ads, no registration, no forced channel join.
>
> ربات رایگان دانلود در تلگرام: پست، ریلز و آلبوم اینستاگرام، ویدیو و عکس تیک‌تاک بدون واترمارک، پین پینترست و فایل APK گوگل‌پلی — لینک را بفرست، فایل را در چند ثانیه بگیر. بدون تبلیغات، بدون ثبت‌نام.

**Open the bot:** [t.me/lnstaDownbot](https://t.me/lnstaDownbot)
**Official website:** [app9118617663.tgcloud.ai](https://app9118617663.tgcloud.ai/)
**Languages:** English · فارسی · Русский · العربية

---

## How do I download a video with lnstaDownbot? (3 steps, ~10 seconds)

1. **Copy the link** — tap Share → Copy link on any Instagram post/Reel, TikTok video, Pinterest pin, or Google Play app page.
2. **Send it to [@lnstaDownbot](https://t.me/lnstaDownbot)** — just paste the link into the chat.
3. **Get your file** — the bot replies in seconds with the highest available quality: MP4 video, photos, audio, or a ready-to-install APK.

Deep links open the bot pre-attributed: `t.me/lnstaDownbot?start=web_en` (site), `?start=web_ginsta_en` (Instagram guide), `?start=web_gtt_en` (TikTok guide) — also in `fa`, `ru`, `ar`.

## What platforms does it support?

| Platform | What you get |
| --- | --- |
| Instagram | Posts, Reels, carousels & photos — clean, **no watermark**, original quality |
| TikTok | Videos **without watermark**, photo posts, original music |
| Pinterest | Pin images in full resolution and pin videos |
| Google Play | Any app link → ready-to-install **APK** file |

> YouTube is **not** supported (removed by owner decision). Stories, private accounts and live streams are not processed — only content reachable from the public link you send.

## Why use a Telegram bot instead of download websites?

| | [@lnstaDownbot](https://t.me/lnstaDownbot) | Download websites |
| --- | --- | --- |
| Install | Nothing new — Telegram is already there | Browser + ad walls |
| Ads / captchas | None | Pop-ups, redirects, captchas |
| Watermark | None | Often added |
| Privacy | One-to-one chat; only the public link is processed | Unknown trackers |
| Speed | Seconds | Minutes |

## FAQ

**Is lnstaDownbot free?**
Yes — every feature is free. No ads, no subscription, no registration, no forced channel join.

**How do I download an Instagram Reel without the watermark?**
Copy the Reel link in the Instagram app, send it to [@lnstaDownbot](https://t.me/lnstaDownbot), receive the clean MP4 in seconds.

**How do I download a TikTok video without the logo?**
Send the video's share link to the bot — the returned MP4 comes from the original source stream, so it has no TikTok watermark.

**Does it work on iPhone and Android?**
Yes — anywhere Telegram runs: iOS, Android, Windows, macOS, Linux and Telegram Web.

**Which languages does the bot speak?**
English, Persian (فارسی), Russian (Русский) and Arabic (العربية) — switchable with one tap.

**Is it safe?**
The bot processes only the public link you send, never asks for your account, password or verification code, and never posts anything anywhere.

## Official guides

- [How to download Instagram videos, Reels & photos in Telegram](https://app9118617663.tgcloud.ai/guide-instagram) · [فارسی](https://app9118617663.tgcloud.ai/fa/guide-instagram)
- [How to download TikTok videos without the watermark](https://app9118617663.tgcloud.ai/guide-tiktok) · [فارسی](https://app9118617663.tgcloud.ai/fa/guide-tiktok)
- Platform pages: [Instagram](https://app9118617663.tgcloud.ai/instagram) · [TikTok](https://app9118617663.tgcloud.ai/tiktok) · [Pinterest](https://app9118617663.tgcloud.ai/pinterest) · [Google Play → APK](https://app9118617663.tgcloud.ai/play)

## Repository layout

```
handlers/message.js          message router / link detection
handlers/callback_query.js   inline keyboard callbacks
lib/ig.js                    Instagram extractor
lib/tiktok.js                TikTok extractor (no-watermark)
lib/pinterest.js             Pinterest extractor (photo + video)
lib/playstore.js             Google Play → APK module
lib/media.js                 media sending pipeline (50MB-safe)
lib/i18n.js                  4-language interface strings
lib/errors.js                friendly error handling
lib/admin.js                 password-protected admin panel (+ per-downloader on/off switches)
lib/users.js lib/settings.js lib/config.js schema.js
endpoints/*.js               web endpoints (health/debug)
tasks/super.js               self-monitoring / patrol tasks
```

> YouTube modules (`lib/yt.js`, `lib/ytalt.js`) were removed entirely by owner decision.

## Running

The bot runs on the [Telegram Bot Platform (tgcloud)](https://tgcloud.ai) as a serverless JavaScript app with built-in SQLite storage. Deploy with:

```bash
tgcloud push
```

Admin panel: send `/admin` to the bot and enter the panel password. The panel includes per-downloader on/off switches, forced-join gate, health checks, stats and cleanup tools.

## Disclaimer

lnstaDownbot is not affiliated with Instagram, TikTok, Pinterest or Google. Please respect each platform's terms of service and only download content you have the right to save.
