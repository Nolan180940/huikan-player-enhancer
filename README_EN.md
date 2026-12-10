# Kankanews Web Playback Enhancer

> 🌐 Language / 语言: [中文](./README.md) | English

Improves the viewing experience on [Kankanews web](https://live.kankanews.com/huikan?id=10): auto-resume, catch-up on past programs, progress-bar seeking.

---

## Usage

### ① Tampermonkey Script (Recommended)

1. Install the [Tampermonkey](https://www.tampermonkey.net/) browser extension
2. Click → [Install script (Codeberg)](https://codeberg.org/Nolan180940/huikan-player-enhancer/raw/branch/master/smg_fivestar.user.js)
3. Open [Kankan News](https://live.kankanews.com/huikan?id=10) and it takes effect automatically

> 📦 The primary public repo has moved to Codeberg: [Nolan180940/huikan-player-enhancer](https://codeberg.org/Nolan180940/huikan-player-enhancer). The GitHub repo is now private and kept as a backup only.

**Features:**
- ✅ Playback state normalization (program-list fields, overlay cleanup)
- ✅ Live (auto-plays the current program on page open, auto-refreshes credentials without interruption)
- ✅ Catch-up (click historical programs on the left to rewatch, supports progress bar seeking)
- ✅ Distraction-free: dismiss trial prompts, keep playing across tab switches
- ✅ Auto re-adapt on SPA route changes
- ✅ Safari / Stay compatible

> Current version v0.34, see [`smg_fivestar.user.js`](./smg_fivestar.user.js)

> v0.34: **fixed total breakage after the page upgraded to v2.48.1.** Measured live: the CDN rejects tokens by their JWT `version` stamp (minted from the request version header) — 2.45.2-stamped tokens get 403 on every URL form, fresh or not; the server caches each minted token per uuid+stream for ~30s, so a stale-version request poisons that window. The signing version now tracks the page bundle dynamically, donor tokens are version-checked (mismatch waits 32s for cache expiry and re-asks the same donor), the current programme joins the donor queue (its detail `live_address` mints under the current version when not copyright-shielded), the watchdog gained initial-load-failure detection (`rs=0` black screen for 60s; the old stall detector required rs>=2), and a bare-URL 403 only falls back to time-shift mode after a fresh token is also rejected.
>
> v0.33: **found and fixed the real cause of the 30-second live stall.** With one identical token: the bare URL returns `#EXT-X-VERSION:3`, 5 segments, `MEDIA-SEQUENCE` +1 every 10s (server-side sliding live window); with `&startTime=` it returns `#EXT-X-VERSION:6`, 3 segments and a `MEDIA-SEQUENCE` that never changes (time-shift form, fixed 30s per request). Since v0.25 live used the shift form, so playback necessarily ran out of data at ~30s — that is exactly the `[Mon]` signature `dCt=0 + rs=2 + full buffer + err=- + m403=0`. Live is back on the bare URL (same as the site's own player), with automatic fallback to the shift form if the bare playlist is ever rejected with 403; in shift mode `startTime` is now rewritten on every manifest load (HLS freezes the poll URL inside `_pollM3U8`'s closure, so rewriting the stored URL never worked), and a dead poll timer is re-armed automatically.
>
> v0.32: stall detection with auto-recovery. `[Mon]` proved the stall signature is `dCt=0 + rs=2 + full buffer + no error + no 403` — HLS thinks the VOD ended. The watchdog now compares `currentTime` each tick and forces a `switchURL` to a fresh window after 30 frozen seconds.
>
> v0.31: fixed live stalling at ~30s. `switchURL` rebuilds the whole HLS instance, dropping hooks installed on the old loader — manifest polling then reuses the fixed `startTime` and stops after 30s (`[Mon]` proved it). Now the stored manifest URLs inside HLS (`config.url` + `currentStream.url` + `player.config.url`) are rewritten to `now-30` every 30s, with the hook installed at build time plus a persistent re-hook.
>
> v0.28: per-second playback monitor (`[Mon]`). One line per second (paused/time delta/buffer/error/token left/403 count) so a spinner can be pinned to the exact second. Error-4 rebuild logic unchanged from v0.27.
>
> v0.27: fixed mid-playback spinner (error 4). wxty segment timestamps trip the transmuxer remux causing decode failure; the old watchdog mistook it for a token problem and burned 3 refreshes then gave up. Now error 4 no longer refreshes the token — the player is rebuilt instead (max 2 attempts).
>
> v0.26: fixed "picture but endless spinner". Switching programs fires 2–3 tv/* requests, each calling `initPlayer` while token bootstrap is still async — the old version built 3 players that tore each other down. Now in-flight idempotent: one build per program, duplicates skipped.
>
> v0.25: fixed total outage after the Oct 2026 page upgrade. The page bundle moved to `v2.45.2`;
> tokens minted with the old signature version (`2.42.23`) are rejected by the CDN with 403,
> and bare manifests (no `startTime`) are rejected too. The signature version now tracks the
> page, and live uses `startTime=now-30` again (200 with `startTime`).
>
> v0.24: fixed catch-up not recovering after a 403 drop (threshold was too high; now a single
> manifest 403 triggers a credential refresh + seamless resume at the same position).
>
> v0.23: fixed catch-up clicks doing nothing. The page periodically rebuilds the program list
> (new items have `can_review=0`), and its own `changeProgram()` begins with
> `if (0 !== can_review || 1 === play)` before continuing. The v0.21 "skip when a player exists"
> guard also skipped re-applying these fields, so newly loaded list items did nothing when
> clicked. Now the playable fields are re-applied regardless of player state.
>
> v0.22: catch-up mid-playback black screen fix. A catch-up program often runs 40–90 min,
> but the playback credential is only valid for ~10 min; the old version never refreshed it,
> so playback froze at ~9 min with a 403 ("network error, try refreshing").
> Now catch-up also runs a watchdog: it refreshes the credential before expiry and resumes
> seamlessly at the same program position.
>
> v0.21: credential validity uses the minimum of the two server-issued timestamps + auto-refresh on live stream 403.

---

### ② Console Paste

Don't want to install any extension? Paste code directly into the browser Console.

1. Open [Kankan News](https://live.kankanews.com/huikan?id=10) and wait for the page to load
2. Press **F12** → **Console** → paste the code → Enter
3. Once you see `✅ 已就绪` you're good to go

**Two modes:**

| Mode | Features | Code |
|------|------|------|
| **A. Live + Catch-up** (Recommended) | Auto-play live on open (auto credential refresh) + click historical programs for catch-up + progress bar seeking | [`CONSOLE.md` Mode A](./CONSOLE.md#模式-a直播--回放v018推荐) |
| **B. Live only** | Backup lite version (page structure changed; only works for some channels; kept as backup) | [`CONSOLE.md` Mode B](./CONSOLE.md#模式-b仅直播精简版不含回放) |

> Current version v0.34. ⚠️ Re-paste after page refresh. See [`CONSOLE.md`](./CONSOLE.md) (code comments in Chinese).

---

## FAQ

| Issue | Symptom | Solution |
|------|------|---------|
| **iOS redirects to mobile site** | Redirected to `m.kankanews.com` with 404 or playback issues | Safari address bar → tap `aA` → **"Request Desktop Website"** (this is the most common pitfall — mobile and desktop pages have completely different architectures). Or iPhone Settings → Safari → Request Desktop Website → add `kankanews.com` |
| **Infinite redirect loop on mobile** | Page flickers between `m.` and `live.` | Fixed in v0.15 via `replaceState`. Works best together with "Request Desktop Website" |
| **Catch-up loads slowly / black screen** | Spinner after clicking a catch-up program | Catch-up supports programs within the past week |
| **Tampermonkey script not working** | Script installed but page unchanged | Check: ① script switch is ON ② not disabled for this site ③ `[SMGTV]` logs in Console |
| **`initPlayer()` error** | Console shows "Cannot read property of undefined" | Wait for the page to fully load before running. Console mode: look for the `[SMGTV] Vue found` log; Tampermonkey mode retries automatically |
| **Overlay mask still showing** | `.image-mask` not hidden | The site may have renamed the class. DevTools → Elements → search the overlay element, add the new class to the CSS |
| **Stay injection not working** | No `[SMGTV]` logs | Stay script settings → injection mode → change to **Page** (not Auto / Content) |
| **Picture but endless spinner** | Picture shows but never plays smoothly, keeps loading | Fixed in v0.26 (single build) + v0.27 (error 4 rebuild instead of token refresh) |
| **Spins after playing a while** | Starts fine then stalls | Fixed in v0.27. Error 4 (decode failure) rebuilds the player instead of refreshing the token |
| **Catch-up click does nothing** | Clicking a past program has no effect | Fixed in v0.23. Playable fields are re-applied after each list refresh |
| **Catch-up black screen mid-playback** | Stalls halfway (~9 min) with "network error, try refreshing" | Fixed in v0.22 (v0.24 lowered the 403 threshold for faster recovery). Catch-up refreshes the credential and resumes at the same position |
| **Stream URL resolves empty** | Address field decrypts to empty string | Handled since v0.13+ for catch-up — credentials are obtained from catch-up addresses instead |

---

## Compatibility

| Platform | Live | Catch-up | Notes |
|------|------|------|------|
| **Windows** Edge / Chrome | ✅ | ✅ | Tested |
| **macOS** Safari (Stay) | ✅ | ✅ | Tested, requires "Request Desktop Website" |
| **iOS** Safari (Stay) | ✅ | ✅ | Tested, must enable "Request Desktop Website" |
| **Android** Kiwi Browser + Tampermonkey | ✅ | ✅ | Theoretically compatible |
| **Firefox** | ⚠️ | ⚠️ | Untested |

---

## Disclaimer

- This project is for learning, research and technical discussion only. Users must ensure their use complies with local laws and the website's terms of service.
- Please support official broadcasts: if programs are officially licensed in your region, prefer the licensed channels.
- The author is not liable for any account, legal, direct or indirect loss arising from the use of this project; use at your own risk.
- If you are a rights holder and believe this project is inappropriate, please contact via Issues and it will be handled promptly.

> ⚠️ Not legal advice. Consult a licensed attorney for formal legal opinions.

---

## License

[MIT](./LICENSE)


---

## Star History

![star-history](cea34e70a9bfa6e33f1330d0cec7f987.jpg)