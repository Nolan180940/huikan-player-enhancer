# 看看新闻网页端播放增强

> 🌐 Language / 语言: 中文 | [English](./README_EN.md)

优化 [看看新闻网页端](https://live.kankanews.com/huikan?id=10) 的观看体验：自动续播、回看历史节目、进度条定位。

---

## 使用方法

### ① Tampermonkey 脚本（推荐）

1. 安装 [Tampermonkey](https://www.tampermonkey.net/) 浏览器插件
2. 点击 → [安装脚本（Codeberg）](https://codeberg.org/Nolan180940/huikan-player-enhancer/raw/branch/master/smg_fivestar.user.js)
3. 打开 [看看新闻](https://live.kankanews.com/huikan?id=10) 即可自动生效

> 📦 主仓库已迁移至 Codeberg（公开）：[Nolan180940/huikan-player-enhancer](https://codeberg.org/Nolan180940/huikan-player-enhancer)。GitHub 仓库已设为私有，仅作备份。

**功能：**
- ✅ 播放状态修正（节目单字段规整、遮罩清理）
- ✅ 直播（打开页面自动播放当前节目，播放凭证过期自动刷新不断流）
- ✅ 回看（点击左侧历史节目即可回看，支持进度条拖动）
- ✅ 免打扰：屏蔽试看提示、标签页切换保持播放
- ✅ SPA 路由切换自动重新适配
- ✅ Safari / Stay 兼容

> 当前版本 v0.34，详见 [`smg_fivestar.user.js`](./smg_fivestar.user.js)

> v0.34：修复页面升级到 v2.48.1 后全灭。实测：CDN 按 JWT 的 `version` 盖章拦截（盖章随请求头 version 铸造，2.45.2 盖章的 token 不论裸 URL 还是 `startTime`、新鲜与否一律 403）；服务端按 uuid+流名缓存新铸 token 约 30 秒，旧版本请求会污染该窗口。现签名版本动态跟随页面 bundle、donor token 增加版本校验（盖章不对等 32s 缓存过期后重问同一 donor）、当前节目加入 donor 队列（其 detail 的 `live_address` 是现成的当前版本 token 源，版权节目仍走回放 donor）；看门狗补初始加载失败检测（`rs=0` 黑屏 60s 强制重刷，旧 stall 检测要求 rs≥2 覆盖不到），裸 URL 403 改为换新 token 后仍被拒才切时移模式。
>
> v0.33：**定位并修掉直播 30 秒卡死的真因**。同一 token 实测：裸 URL 返回 `#EXT-X-VERSION:3`、5 个分片、`MEDIA-SEQUENCE` 每 10 秒 +1（服务端原生滑动窗口）；带 `&startTime=` 返回 `#EXT-X-VERSION:6`、3 个分片、`MEDIA-SEQUENCE` 永远不变（时移形态，每次只给固定 30 秒）。v0.25 起直播走了时移形态，播完 30 秒自然没新数据 —— 这就是 `[Mon]` 里 `dCt=0 + rs=2 + buf 满 + err=- + m403=0` 的来源。现直播改回裸 URL（与页面自带播放器一致），并保留裸 URL 被 403 时自动降级到时移形态的兜底；时移模式下每次 manifest 加载都逐次重写 `startTime`（HLS 把轮询 URL 冻在 `_pollM3U8` 闭包里，改存起来的 URL 没用），轮询定时器被中断时自动重启。
>
> v0.32：新增 stall 检测与自动恢复。`[Mon]` 实证卡住时 `dCt=0 + rs=2 + buf 满 + 无错无 403`——HLS 以为 VOD 播完了。看门狗每 tick 比对 `currentTime`，连续 30 秒不动就 `switchURL` 到新窗口强制续播。
>
> v0.31：修复直播 30 秒卡死。`switchURL` 会重建整个 HLS 实例，之前挂在旧 loader 上的钩子全丢，manifest 轮询用回固定 `startTime` → 播完 30 秒就停（`[Mon]` 实证）。现每 30 秒直接改写 HLS 内部存的 manifest URL（`config.url` + `currentStream.url` + `player.config.url`）前移到 `now-30`，并在建播放器时就地挂钩 + 常驻重挂。
>
> v0.28：新增秒级播放监控（`[Mon]`）。每秒一行（paused/时间推进/缓冲/error/token 剩余/403 计数），转圈时一眼看出卡在哪一秒。error 4 重建逻辑保持 v0.27 不变。
>
> v0.27：修复播一会儿转圈（error 4）。wxty 分片时间戳会 trip transmuxer 的 remux导致解码失败；旧看门狗误判为 token 问题白刷 3 次后放弃。现 error 4 不再刷 token改为重建播放器让 transmux 重来（最多 2 次）。
>
> v0.26：修复“有画面但一直转圈”。切节目时页面连发 2–3 个 tv/* 请求每个都调 `initPlayer`，而 token 自举是异步的 → 旧版会连建 3 个播放器互相撕扯。现加 in-flight 幂等：同一节目只建一次后续重复调用直接跳过。
>
> v0.25：修复 2026-10 页面升级后的全灭。页面 bundle 升级到 `v2.45.2`，旧版签名（`2.42.23`）签出的 token 会被 CDN 直接 403；同时裸 manifest（无 `startTime`）也被拒。现签名版本跟随页面，直播改回 `startTime=now-30` 形态（带 `startTime` 即 200）。
>
> v0.24：修复回看 403 断流后不自动恢复（触发阈值过高，改为一遇 manifest 403 即刷新凭证并原位续播）。
>
> v0.23：修复回看点不动。页面会定时重建节目单（新条目 `can_review=0`），
> 而页面自身的 `changeProgram()` 开头就是 `if (0!==can_review||1===play)` 才继续，
> v0.21 为防重复建播放器加的“已有播放器就跳过”守卫把字段重贴也一并跳过了 →
> 新加载的节目单点历史节目无反应。现改为无论是否有播放器都重贴可播字段。
>
> v0.22：回看中途黑屏修复。回看节目常 40–90 分钟，但播放凭证有效期仅 10 分钟，
> 旧版不会刷新 → 播到约 9 分钟时 403 黑屏（“网络错误 请试试刷新”）。
> 新版回看也接入看门狗：凭证到期前自动刷新，并在原节目位置无缝续播。
>
> v0.21：播放凭证有效期取服务端两个时间字段的最小值 + 直播流 403 自动刷新。

---

### ② Console 粘贴

不想装插件？直接在浏览器 Console 里粘贴代码。

1. 打开 [看看新闻](https://live.kankanews.com/huikan?id=10)，等页面加载完成
2. 按 **F12** → **Console** → 粘贴代码 → 回车
3. 看到 `✅ 已就绪` 即可使用

**两个模式：**

| 模式 | 功能 | 代码 |
|------|------|------|
| **A. 直播 + 回看**（推荐） | 打开即播当前直播（凭证自动刷新）+ 点击历史节目回看 + 进度条拖动 | [`CONSOLE.md` 模式 A](./CONSOLE.md#模式-a直播--回放v018推荐) |
| **B. 仅直播** | 备用精简版（页面结构变化后仅部分频道可用，保留备用） | [`CONSOLE.md` 模式 B](./CONSOLE.md#模式-b仅直播精简版不含回放) |

> 当前版本 v0.34。⚠️ 刷新页面后需要重新粘贴。详见 [`CONSOLE.md`](./CONSOLE.md)

---

## 常见问题

| 问题 | 现象 | 解决方案 |
|------|------|---------|
| **iOS 跳转手机版** | 访问后跳到 `m.kankanews.com`，页面 404 或播放异常 | Safari 地址栏 → 点 `aA` → **"请求桌面网站"**（这是最需要注意的，因为手机版和桌面版网页架构不一样，这是你最有可能遇到的问题）。或 iPhone 设置 → Safari → 请求桌面网站 → 加入 `kankanews.com` |
| **手机端无限跳转** | 页面在 `m.` 和 `live.` 之间疯狂闪烁 | v0.15 已用 `replaceState` 修复。配合"请求桌面网站"效果最佳 |
| **回看加载慢/无画面** | 点击回看后转圈但无画面 | 回看支持一周内的节目 |
| **Tampermonkey 不生效** | 脚本已安装但页面无变化 | 检查：① 脚本开关是否打开 ② 是否被当前站点禁用 ③ Console 有无 `[SMGTV]` 日志 |
| **`initPlayer()` 报错** | 控制台 "Cannot read property of undefined" | 等页面完全加载后再运行。Console 方式看 `[SMGTV] Vue found` 日志；Tampermonkey 方式会自动重试 |
| **提示遮罩仍显示** | `.image-mask` 未被隐藏 | 网站可能改了 class 名。DevTools → Elements → 搜索对应元素，找到新 class 加入 CSS |
| **Stay 注入无效** | 无 `[SMGTV]` 日志 | Stay 脚本设置 → 注入方式 → 改为 **Page**（非 Auto / Content） |
| **有画面但一直转圈** | 能看到画面但播不顺畅、反复加载 | v0.26 已修复多建播放器；v0.27 修复 error 4 误刷 token改为重建播放器 |
| **播一会儿转圈** | 开播正常，一段时间后卡住 | v0.27 已修复。error 4（解码失败）不再刷 token改为重建播放器 |
| **回看点击无反应** | 点历史节目没反应/不切换 | v0.23 已修复。节目单刷新后自动重贴可播字段 |
| **回看中途黑屏** | 播到一半（约 9 分钟）卡住，显示“网络错误 请试试刷新” | v0.22 已修复（v0.24 调低了 403 触发阈值，恢复更及时）。回看自动刷新播放凭证并在原位置续播 |
| **流地址解析为空** | 地址字段解密后为空 | v0.13+ 已处理，改从回看地址提取播放凭证构建偏移 URL |

---

## 兼容性

| 平台 | 直播 | 回看 | 备注 |
|------|------|------|------|
| **Windows** Edge / Chrome | ✅ | ✅ | 已测试 |
| **macOS** Safari（Stay） | ✅ | ✅ | 已测试，需开启"请求桌面网站" |
| **iOS** Safari（Stay） | ✅ | ✅ | 已测试，必须开启"请求桌面网站" |
| **Android** Kiwi Browser + Tampermonkey | ✅ | ✅ | 理论兼容 |
| **Firefox** | ⚠️ | ⚠️ | 未测试 |

---

## 免责声明

- 本项目仅供学习研究与技术交流，使用者需自行确保符合所在地法律法规与网站服务条款。
- 请支持正版：如所在地区有赛事的正版授权渠道，请优先使用正版观看。
- 作者不对使用本项目导致的账号、法律或任何直接／间接损失负责；使用即视为自愿承担全部风险。
- 如权利人认为本项目不妥，请通过 Issues 联系，作者将及时处理。

> ⚠️ 非法律建议。如需正式法律意见，请咨询执业律师。

---

## License

[MIT](./LICENSE)

---

## Star History

![star-history](cea34e70a9bfa6e33f1330d0cec7f987.jpg)