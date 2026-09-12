# Watch Five-Star Sports / SMG TV Channels

> 🌐 Language / 语言: [中文](./README.md) | English

When watching Five-Star Sports and other SMG channels on [Kankan News](https://live.kankanews.com/huikan?id=10), copyrighted programs like F1 show a **"copyright restricted"** notice. This project bypasses this restriction and supports program replay.

---

## Usage

### ① Tampermonkey Script (Recommended)

1. Install the [Tampermonkey](https://www.tampermonkey.net/) browser extension
2. Click → [Install script (Codeberg)](https://codeberg.org/Nolan180940/f1-live/raw/branch/master/smg_fivestar.user.js)
3. Open [Kankan News](https://live.kankanews.com/huikan?id=10) and it takes effect automatically

> 📦 The primary public repo has moved to Codeberg: [Nolan180940/f1-live](https://codeberg.org/Nolan180940/f1-live). The GitHub repo is now private and kept as a backup only.

**Features:**
- ✅ Bypass copyright restrictions (`is_shield` / `is_review` / `copyright_image`)
- ✅ Live (auto-plays the current program on page open, auto-refreshes token without interruption)
- ✅ Replay (click historical programs on the left to rewatch, supports progress bar seeking)
- ✅ Block trial countdown and tab-switch pause
- ✅ Auto re-patch on SPA route changes
- ✅ Safari / Stay compatible

> Current version v0.21, see [`smg_fivestar.user.js`](./smg_fivestar.user.js)
>
> v0.21 fix: token validity now uses `min(exp, volcTime)` (the CDN actually enforces `volcTime`, ~10 min, not the JWT `exp` of 12h) + live manifest-403 circuit-breaker refresh.

---

### ② Console Paste

Don't want to install any extension? Paste code directly into the browser Console.

1. Open [Kankan News](https://live.kankanews.com/huikan?id=10) and wait for the page to load
2. Press **F12** → **Console** → paste the code → Enter
3. Once you see `✅ 已就绪` you're good to go

**Two modes:**

| Mode | Features | Code |
|------|------|------|
| **A. Live + Replay** (Recommended) | Auto-play live on open (auto token refresh) + click historical programs for replay + progress bar seeking | [`CONSOLE.md` Mode A](./CONSOLE.md#模式-a直播--回放v018推荐) |
| **B. Live only** | Backup lite version (deprecated — server has emptied stream URLs since v0.18, only usable for other channels, NOT for Five-Star Sports F1 live; kept as backup for other channels) | [`CONSOLE.md` Mode B](./CONSOLE.md#模式-b仅直播精简版不含回放) |

> Current version v0.21. ⚠️ Re-paste after page refresh. See [`CONSOLE.md`](./CONSOLE.md) (code comments in Chinese).

---

## FAQ

| Issue | Symptom | Solution |
|------|------|---------|
| **iOS redirects to mobile site** | Redirected to `m.kankanews.com` with 404 or copyright notice persisting | Safari address bar → tap `aA` → **"Request Desktop Website"** (this is the most common pitfall — mobile and desktop pages have completely different architectures). Or iPhone Settings → Safari → Request Desktop Website → add `kankanews.com` |
| **Infinite redirect loop on mobile** | Page flickers between `m.` and `live.` | Fixed in v0.15 via `replaceState`. Works best together with "Request Desktop Website" |
| **Replay loads slowly / black screen** | Spinner after clicking a replay program | Replay supports programs within the past week |
| **Tampermonkey script not working** | Script installed but page unchanged | Check: ① script switch is ON ② not disabled for this site ③ `[SMGTV]` logs in Console |
| **`initPlayer()` error** | Console shows "Cannot read property of undefined" | Wait for the page to fully load before running. Console mode: look for the `[SMGTV] Vue found` log; Tampermonkey mode retries automatically |
| **Copyright mask still showing** | `.image-mask` not hidden | The site may have renamed the class. DevTools → Elements → search `copyright`, add the new class to the CSS |
| **Stay injection not working** | No `[SMGTV]` logs | Stay script settings → injection mode → change to **Page** (not Auto / Content) |
| **Replay freezes after 30s** | Playback stalls after 30 seconds | Fixed in v0.17. Dynamic `startTime` + `switchURL` source switching |
| **E.a decrypts to empty URL** | `live_address` decrypts to empty string | Bypassed since v0.13+ for replay — token is obtained directly instead of from the live stream |

---

## Compatibility

| Platform | Live | Replay | Notes |
|------|------|------|------|
| **Windows** Edge / Chrome | ✅ | ✅ | Tested |
| **macOS** Safari (Stay) | ✅ | ✅ | Tested, requires "Request Desktop Website" |
| **iOS** Safari (Stay) | ✅ | ✅ | Tested, must enable "Request Desktop Website" |
| **Android** Kiwi Browser + Tampermonkey | ✅ | ✅ | Theoretically compatible |
| **Firefox** | ⚠️ | ⚠️ | Untested |

---

## Disclaimer

- This project is for learning, research and technical discussion only. Users must ensure their use complies with local laws and the website's terms of service.
- Please support official broadcasts: if F1 or other programs are officially licensed in your region, prefer the licensed channels.
- The author is not liable for any account, legal, direct or indirect loss arising from the use of this project; use at your own risk.
- If you are a rights holder and believe this project infringes your rights, please contact via Issues and it will be handled promptly.

> ⚠️ Not legal advice. Consult a licensed attorney for formal legal opinions.

---

## License

[MIT](./LICENSE)


---

## Star History

![star-history](cea34e70a9bfa6e33f1330d0cec7f987.jpg)