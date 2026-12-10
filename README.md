# InstaDown — @lnstaDownbot

> The all-in-one Telegram downloader bot: **YouTube · Instagram · TikTok · Pinterest** — free, fast, HD, no watermark.
>
> ربات دانلود همه‌چیز در تلگرام: یوتیوب، اینستاگرام، تیک‌تاک و پینترست — رایگان، سریع، با بالاترین کیفیت و بدون واترمارک.

**Open the bot:** [t.me/lnstaDownbot](https://t.me/lnstaDownbot)
**Official website:** https://h095157497.github.io/lnstaDownbot/

---

## What can it do?

| Platform | What you get |
| --- | --- |
| YouTube | Videos, Shorts & clips in the highest available quality (up to 720p+), plus audio/MP3 |
| Instagram | Posts, Reels, carousels & photos — clean, **no watermark**, original quality |
| TikTok | Videos **without watermark**, with the original music, plus photos |
| Pinterest | Images in full resolution and pinned videos |

Languages inside the bot: **English · فارسی · Русский · العربية**

## Why InstaDown?

- No registration, no ads, no limits — just send a link.
- Smart fallback engine: if one source is slow or down, the bot automatically retries with alternative sources.
- Multi-language interface, clean minimal design.
- Free forever.

## Repository layout

```
handlers__message.js        message router / link detection
handlers__callback_query.js inline keyboard callbacks
lib__ig.js                  Instagram extractor
lib__tiktok.js              TikTok extractor (no-watermark)
lib__pinterest.js           Pinterest extractor (photo + video)
lib__playstore.js           Google Play / APK module (legacy, being removed)
lib__media.js               media sending pipeline (50MB-safe)
lib__i18n.js                4-language interface strings
lib__errors.js              friendly error handling
lib__admin.js               password-protected admin panel
lib__users.js lib__settings.js lib__config.js schema.js
endpoints__*.js             web endpoints (health/debug)
```

> Note: `lib__apkdata.js` (a ~720 KB base64 asset) is intentionally kept out of the repository and is being removed from the bot entirely.

## Running

The bot runs on the [Telegram Bot Platform (tgcloud)](https://tgcloud.ai) as a serverless JavaScript app with built-in SQLite storage. Deploy with:

```bash
tgcloud push
```

## Disclaimer

InstaDown is not affiliated with YouTube, Instagram, TikTok or Pinterest. Please respect each platform's terms of service and only download content you have the right to save.
