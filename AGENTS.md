# AGENTS.md — notes for Cursor / Codex / AI maintainers

## What this is
「小瑪莉」fruit-machine web game with Running-Light / Pachislot / Medal / Bingo
plus Lucky Wheel / Gacha / Sic Bo / Pachinko / Ball-draw / Roulette stage overlays. **Pure static** (HTML/CSS/vanilla JS), no build, no dependencies.
Deployed as-is to GitHub Pages from repo root, and to Cloudflare Workers static assets (https://xiaomali-game.chihfu-chen-tw.workers.dev/ — `wrangler.jsonc` in repo root with `assets.directory: "."`; Workers Builds auto-deploys `main` and builds PR previews; `.assetsignore` keeps `.git`/docs out). Fake play credit only. Keep cabinet UI.

Live: https://chenchihcu.github.io/xiaomali-game/
Repo: https://github.com/chenchihcu/xiaomali-game

## Structure
| File | Role |
|---|---|
| `index.html` | Real-cabinet layout: `.cabinet` → `.marquee` → `.topper` … → `#flourishLayer` → `.glass` (`#stageOverlay` bonus UIs; `#board` track; `#center` = JP + **3 reels** + dice + `#onceBanner` + VFD) → `#betpanel` → `.deck` → disclaimer. Settings/help. Scripts: `engine.js` then `game.js` (`defer`). |
| `theme-neon.css` | **Neon cabinet skin** (loaded after `styles.css`, scoped to `html.neon`): glass/chrome/neon look, LED chase, bloom states, icon-coded meters (WIN trophy / CREDIT coins / JP crown / LINE grid), win burst + rising `+N` (fever banner fades while `+N` is up via `.cabinet.pop-live`). Stage overlays (`.stage-overlay[data-kind]` emblem + accent, dice drawn as pips via `data-v`, LED-ring wheels) and sheets (settings/help/confirm/first-tip: glass + cyan bezel, toggle switches, icon labels for weights / volume / progress) are themed too. `celebrateHit({ pop })` = the real credited amount for the `+N` (pass `pop: 0` when `amount` is only a tier hint). Only transform/opacity animate; every blink ≤2.5 Hz (WCAG 2.3.1); `prefers-reduced-motion` stops chases/bursts. Remove `class="neon"` on `<html>` to fall back to the classic wood skin. |
| `styles.css` | `--u` = 1/100 of `--W`. `--W` fitted by `fitCabinet()` to safe viewport (iPhone 16 Pro Max 430×932 first). Textured wood/metal/felt + original painted art (SVG). Portrait-first; `fit-1`/`fit-2` density. |
| `engine.js` | Pure logic → `XiaomaliEngine`. `resolveRound(...)` → steps: `once` / `land` / `bonus` / `jp` / `super` / `slot` / `fever` / `bingo` / `luckyWheel` / `gacha` / `sicbo` / `pachinko` / `ballDraw` / `roulette`. Cap `MAX_ONCE_MORE_CHAIN`; ≤1 mini-stage/round. |
| `game.js` | UI: light FX, reels + slot stop-feel, FEVER/bingo, **cabinet stage overlays** (wheel/gacha/sicbo/pachinko/draw/roulette), flourishes, settings. Animates engine steps only. |
| `sim.js` | `node sim.js [rounds]` balance check (not loaded in browser). Also prints HOLD lock-bonus RTP contribution / trigger / fill rate and a rules self-check. |
| `icon*`, `manifest.webmanifest` | PWA-ish home screen (no service worker). |
| `wrangler.jsonc`, `.assetsignore` | Cloudflare Workers Builds config (static assets from repo root; merge to `main` auto-deploys, PRs get preview builds) and the upload exclusion list (`.git`, `*.md`, tooling, `wrangler.jsonc` itself). |

## Settings (localStorage `xiaomali.settings.v1`)
- `preset`: `easy` \| `normal` \| `hard` \| `custom`
- `weights`: per-symbol (+ `once`, `small`) 0–3
- `bonusRate`: 中彩機率 — scales 送燈／開火車／三元四喜、三輪／FEVER、**and** wheel/gacha/sicbo/pachinko/draw/roulette entry
- `onceRate`: scales 連跑／大 ONCE MORE grant chances **and** `superRun` entry
- `jpRate`: scales JP pot growth (`JP.rate × jpRate`)
- `startCredit`: 100–99999 (reset button)
- `betUnit`: 1–10 credit per bet tap
- `sfxVol` / `bgmVol`: 0–1
- `modes`: `{ once, onceMulti, onceBig, song, train, sanyuan, jp,
  slotBonus, fever, bingo,
  luckyWheel, gacha, sicbo, pachinko, ballDraw, roulette,
  reverse, skip, doubleRun, fakeStop, superRun }`
- `music`: `off` \| `arcade` \| `breezy` \| `festive` \| `retro` \| `neon`

Credit/win/sound/jp/lastBets/bingo/holds/`savedAt`: `xiaomali.v1`.
Settings sheet: sticky nav chips + search, progress card with 立即儲存／匯出／匯入／清除.
Bingo 3×3 cells use the same `iconHTML` fruit-reel art as the track (not 蘋橙芒 text).
Cabinet toys: always-on mini lucky wheel + BONUS pending lamp in `#cabToys`.
Visual: denser procedural textures, DPR `--dpr` hairlines, sharper deck/knob SVGs.

## Stages & light modes (toggleable)
| Mode | Trigger | Effect |
|---|---|---|
| `slotBonus` | Special full tiles (77/star/bar) or ONCE MORE | 3-reel bonus; possible free spin |
| `fever` | JP / mult≥20 / special lamp / solid hit (≥totalBet) | 2–3 FEVER light runs |
| `bingo` | Paying land marks 3×3; line pays floor(bet/4) | Mission board under hold lamps |
| `luckyWheel` | Special full tile / ONCE MORE | Overlay wheel → `floor(totalBet×mult/6)` |
| `gacha` | Special / ONCE MORE | Capsule tier N–SSR; pays bet×payMult if symbol bet |
| `sicbo` | Special / ONCE MORE | 3 dice big/small/triple overlay |
| `pachinko` | Special / ONCE MORE | Peg path → pocket mult overlay |
| `ballDraw` | Special / ONCE MORE | Draw 1–3 balls; match bet symbols |
| `roulette` | Special / ONCE MORE | 0–12 electronic wheel overlay |
| `reverse` / `skip` / `fakeStop` | Per light-run roll | Animation FX on `step.fx` |
| `doubleRun` | On land | Second paying lamp |
| `superRun` | After paying/special land | 3–8 chained stops |

## Cabinet FX (mostly visual)
Frame LED rails, side lamps, 假保留燈, FEVER/READY, coin cascade / horse dash flourishes.

**Win tiers** (`showWinTier`, game.js, visual only): roundWin ÷ totalBet ≥3 NICE / ≥10 BIG / ≥25 MEGA, any JP → JACKPOT; burst + count-up + coins, tap to skip, reduced motion = static number. **HOLD 鎖燈 Bonus** (engine `LOCK_BONUS` + `resolveLockBonus`, step `lockBonus`, mode `lockBonus`): rolled after a non-ONCE land (≤1/round; rng drawn only when the mode is on, so mode-off results are bit-identical to before). Seed 3 locks, 3 respins, any new lock resets to 3; all 24 → JP pot (sets `jpWin`, pot resets) else 50× bet. **Sound** (`Sound`, Web Audio synth only, master bus = soft compressor, voice budget 28, shared noise buffer): `spinStart` / throttled pitch-ramped `chase` (≥45 ms) / `stop` / `tapUI` / `tier(id)` / throttled `count` (≥70 ms) / `lockSeed` / `lockOn` / `respin` / `lockFull`; unlocked on first gesture, suspended on `visibilitychange`; default `sfxVol` 0.35. **Haptics** (`Haptics.pulse(tier)`, `settings.haptics`): `navigator.vibrate` where present, else iOS 18 hidden `<input type=checkbox switch>` label-click tap; throttled ≥140 ms, never in the chase loop. **Perf rules**: reel free-spin is the compositor `reelFree` animation (don't write `--ri` per frame; `--ri` is a non-inherited `@property`); `setLight` only touches tiles whose class changes; no `filter` on reel strips. QA hooks: `__xiaomali.debugWinTier(id, amount)`, `debugLockBonus(full)`, `debugStage(kind)` — visual only, no credit.
Classes on `#cabinet`: `fx-spin` / `fx-reach` / `fx-expect` / `fx-win` / `fx-fever`
(+ brief `haptic-bump` / `haptic-bump-big` CSS bounce on hits).
Special / ONCE MORE land → engine tags `step.trigger` on `slot` / cabinet stages; UI `cueStageEntry()` pulses that lamp then opens the stage; stage pays call `celebrateHit()` again.
Win hits call `celebrateHit()` → tiered Web Audio fanfare (original synth, `Sound.on`
gates mute/silent), BGM duck, screen flash (CSS only — **no Camera**), multi-light
cascade, particle burst, FEVER splash, and public `navigator.vibrate` patterns.
Respects `prefers-reduced-motion` (skips heavy motion; tiny vibrate only).
Bingo marks and stage pays are real (fake credit); flourishes are not.

## UI 防呆 (guards)
- `why.*()` in `game.js` returns a reason string (blocked) or `null` for every action
  (`start/clear/all/bet(i)/dbl/rebet/auto/collect/gamble/open/wash/reset`). `render()` greys
  controls via `.off` + `aria-disabled` (not native `disabled`) so a tap still explains why via `toast()`.
- Action functions re-check `why.*` themselves (keyboard/console paths too). `state.busy` is set
  synchronously before any `await`; `guarded()` adds a per-action cooldown (double-tap, Space on a
  focused button, key repeat ignored). One pending `autoTimer` only.
- Auto stops with a toast as soon as CREDIT+WIN can't cover the next pattern.
- 洗分 and 重設分數 go through `confirmBox()` (`#confirmDialog`).
- Settings: `validateSettings()` clamps/snaps every value to the slider `min/max/step` in `index.html`
  (single source of truth), repairs all-zero fruit weights, and `settingsWarnings()` lists ineffective
  combos in `#setAlert`. Dependent controls (連跑/大 ONCE MORE, rate sliders) grey out when their mode is off.
  Loaded/console settings are validated too (`__xiaomali.setSettings` returns `{fixed, errors, warnings}`).

## Game rules in code
- Stop = `effectiveWeights` (ONCE MORE weight 0 if `modes.once` off).
- `resolveRound` steps (order): `once` / `land` (+ optional `double`) / `bingo` / `bonus` / `jp` / `super` / `slot` / `fever`.
  - Landing on ONCE MORE queues free light-runs (`single` 1 / `multi` 2–4 / `big` 3–5). Cap `MAX_ONCE_MORE_CHAIN`. UI countdown only — do not re-roll in `game.js`.
  - Cabinet mini-stages share `STAGE_ENTRY` (special/ONCE); ≤1/round. Stage pay uses `max(1, floor(totalBet×mult/6))` when mult>0. `opts.forceStage` skips the rate roll once.
  - `land.fx` / `once.fx` drive `runLight` (reverse/skip/fakeStop).
- Classic bonus: `song` / `train` / `sanyuan`. JP: big BAR + BAR bet.
- Stages: `slot` (reel ids + match/gained/freeSpin), `fever` (runs[]), `super` (stops[]), `bingo` (cell/lines/board).
- Big/small: 1–4 / 6–9 / 5 push. Center reels cosmetic in base play; **slot bonus** uses them with staggered stop-feel.
- Prefer short Traditional Chinese UI copy on portrait.
- Layout follows real 小瑪莉 cabinets — don't reintroduce app-style top bars.
- Controls: `.btn` arcade push-button; bet keys on deck; LEDs in payout strip.
- Track / bet icons: CSS/SVG glossy fruit (`iconHTML`), not copyrighted IP. 77 / BAR / ONCE MORE are vector SVG too (no text nodes); names live in `aria-label`.
- Neon skin hides name-only labels (WIN/CREDIT/HOLD/KEEP/MISSION/WHEEL/BONUS/BET plates, 開始 label) — keep the element + its `aria-label`/`title`; don't re-add text where an icon/colour+shape already says it.

## Viewport / iPhone 16 Pro Max
- Target CSS: **430×932** portrait, `viewport-fit=cover`, safe-area insets for notch / home indicator.
- `html, body` are `overflow: hidden` + `body { position: fixed; inset: 0 }` (no page scroll).
- `fitCabinet()` (game.js) resolves `--pad-t` / `--pad-b` / `--safe-*` via a probe element (because `getPropertyValue` returns unevaluated `max()`/`env()` strings), measures cabinet height at `--Wmax`, applies `fit-1` / `fit-2` density (topper/deck/board compaction), then shrinks `--W` with iterative nudge so the machine clears the safe content box. Re-runs on `resize` / `orientationchange` / `visualViewport` / bingo visibility.
- Enriched `.topper` (wings + HOLD + bingo/mission) is height-budgeted; fit levels shrink min-height / wing art / captions before width shrink.
- Touch targets ≥ 44px (knobs, chips, buttons, bet keys `min-width/min-height`). Fit-2 also tightens horizontal deck/cabinet pads so 8 bet keys stay ≥44px on short Safari heights. Settings/help sheets scroll inside the dialog only.
- **Landscape (956×440 etc.)**: `fitCabinet()` switches to `html.land` (two-column grid: `.glass` left sized by `--Wg`, marquee/topper/deck right sized by `--W`, `--Wland` = app width) via `fitLandscape()`. Body pads `env(safe-area-inset-left/right)`. Desktop/tall windows keep the portrait column.
- Zoom: viewport meta no longer sets `maximum-scale`/`user-scalable=no` (iOS ignores them anyway). `.cabinet { touch-action: pan-y }` + scoped `gesturestart` block pinch/double-tap zoom on the game only; dialogs stay zoomable. Inputs ≥16px (no focus zoom).
- Background: `visibilitychange` hidden → save, stop 自動, stop BGM, suspend AudioContext.
- FX: win sparkles, 3-step lamp trails, reel bounce, FEVER splash/ring — all original CSS/SVG, no IP.

## How to test
```bash
python3 -m http.server 8000
node sim.js 50000          # RTP / hit / LUCKY / JP rates per preset
```
- DevTools device: **iPhone 16 Pro Max** portrait (430×932); also try Safari chrome (~746), ~746+safe, ~700, ~804 svh-ish. Confirm no clip into safe-area and no page scroll.
- Console: `__xiaomali.state`, `.settings`, `.Music`, `.setSettings(...)`, `.pickTarget()`.
- iOS/WebKit: tap once to unlock; `Sound.unlock` awaits `resume` + silent buffer before BGM/SFX. Hardware mute still silences Web Audio. Tab-visible resumes suspended AudioContext.

## 部署（給 AI／維護者）

純靜態站點，無 build。Cloudflare Workers 已接 Workers Builds 自動部署：merge／push 到 `main` 後自動部署正式站，PR 會產生 Preview build。設定檔 `wrangler.jsonc` 在 repo 根目錄（`name: xiaomali-game`、`compatibility_date: 2026-10-01`、`assets.directory: "."`、`previews: {}`）；`.assetsignore` 排除 `.git`、`*.md` 文件與工具檔，`wrangler.jsonc` 本身亦在排除清單內、不會被當靜態資產上傳。

| 目標 | URL |
|---|---|
| GitHub Pages | https://chenchihcu.github.io/xiaomali-game/ |
| Cloudflare Workers | https://xiaomali-game.chihfu-chen-tw.workers.dev/ |

**Cloudflare 帳戶 ID**（識別用，非秘密）：`85d4c471e237f8ed4f932dac0c4aa18a`

**API 權杖**：僅能透過環境變數 `CLOUDFLARE_API_TOKEN` 提供；**禁止**寫入 repo、禁止在 commit／PR／log／對話中列印或貼上 token 值。

手動部署 Workers 靜態資產（僅自動部署不可用、且使用者明確要求時作為備援；下列旗標與 `wrangler.jsonc` 內容一致，執行前請確認本機已設定 `CLOUDFLARE_API_TOKEN`）：

```bash
CLOUDFLARE_ACCOUNT_ID=85d4c471e237f8ed4f932dac0c4aa18a \
WRANGLER_CACHE_DIR=/tmp/wrangler-cache \
npx wrangler deploy --name xiaomali-game --assets . --compatibility-date 2026-10-01
```

Agent 約束：
- merge 到 `main` 即觸發 Workers 正式站自動部署、PR 觸發 Preview build；未獲使用者明確要求時，不要 merge、也不要手動 deploy。勿改 game 程式碼來「配合部署」。
- GitHub Pages 與 Workers 皆由 `main` 自動發布（兩端 URL 不同）；merge 後兩端都會更新，不需再手動同步 Workers。

## Conventions
- Build-free: no bundler, framework, CDN, or external fonts.
- UI copy: Traditional Chinese. Code/comments: English.
- No copyrighted characters/logos/music samples — Emoji + CSS/SVG + procedural audio only.
- Keep 娛樂用／虛擬分數 disclaimer (footer, dialogs, README).
- Touch targets ≥ 44px; bet keys `pointerdown` + hold-repeat. Post-round unpaid preview keeps the whole pattern when bumping one fruit (no wipe).
- Persist: `save()` always folds paid stakes into stored CREDIT (mid-spin refresh must not eat the bet). While a round animates, `roundPersist` freezes stored WIN/bingo at round-start so refresh cannot keep partial wins and the stake refund together. Bingo UI applies per-step `step.board` (not the final board up front).
- Settings: `onceRate` slider stays live when `superRun` is on (it scales 超跑 even if 連跑／大 ONCE are off).
- End-of-round FX: `start()` `finally` strips stuck `fx-spin`/`reach`/`expect`/`fever` only — do not `FX.clear()` after `FX.win()` or the win pulse vanishes.
- Hold lamps: `holdsSpin()` is visual-only; never write `holdCount` except via `holdsSet` at round end / idle / JP cue. Persist `holdCount`; freeze it in `roundPersist` while busy.
- Bingo LINE meter (`bingoLineWins`) is lifetime completed lines (board clears on hit). 雙燈 paying lands also mark bingo.
- JP pot (`nextJpPot`) only runs while `modes.jp` is on.
- `cabinet.stage-open` disables deck pointer-events during mini-stages. `animGen` aborts orphan reel RAFs on round end.

## Changing odds
1. Edit `engine.js` `TRACK[].w` / `PRESETS` / `BONUS.*.chance` / stage chances (`SUPER_RUN`, `SLOT_BONUS`, `FEVER_STAGE`, `LIGHT_FX.doubleRun`) / `JP`.
2. Run `node sim.js` and aim entertainment RTP: **normal ≈ 95–100%** all-bet, easy ~115–125%, hard ~75–85% (see `AUDIT.md`).
3. `small` weight is the main house-edge lever (more ×3 stops → lower RTP). Stages stack on top of classic lights.
4. Settings UI exposes presets + 中彩／連跑／JP rates + weight sliders + volumes — prefer those for player-facing knobs.
5. Slot bonus pays only when the matched symbol was bet. Bingo detects all completed lines before clearing cells.

## Code Review Rules

審查 PR 時逐項核對；下列只列本 repo 已驗證的規則（來源：本檔上文與 `README.md`），未在程式／文件證實的數字或流程不要當成既定規則引用。

### 判定邏輯
- 純邏輯在 `engine.js`（`resolveRound(...)` 產生 steps），`game.js` 只演出 steps；UI 不得重擲（re-roll）引擎已決定的結果（例如 ONCE MORE 佇列、舞台觸發）。
- 每局至多 1 個 mini-stage；ONCE MORE 連鎖受 `MAX_ONCE_MORE_CHAIN` 上限約束。舞台賠付沿用既有公式（`max(1, floor(totalBet×mult/6))`，mult>0 時），改公式須同步更新本檔與 `sim.js` 斷言。
- 停燈權重用 `effectiveWeights`（`modes.once` 關閉時 ONCE MORE 權重為 0）；slot bonus 只在押中該符號時賠付；bingo 先偵測全部完成線再清除格子。
- 改機率（`TRACK[].w`／`PRESETS`／`BONUS.*.chance`／舞台機率／`JP`）須附 `node sim.js` 結果，RTP 目標依上文「Changing odds」（normal ≈ 95–100% all-bet、easy ~115–125%、hard ~75–85%）；視覺效果（flourish、win tier、hold lamps 動畫）不得寫入分數或判定狀態。
- 存檔不變量：`save()` 將已付押注折入 stored CREDIT；動畫期間 `roundPersist` 凍結局初 WIN/bingo；bingo 依每 step 的 `step.board` 套用，不得提前套用最終盤面。

### 時區
- 涉及日期／時間的顯示、存檔時間（`savedAt`）與紀錄一律以 `Asia/Taipei` 為準；不得假設 UTC 或瀏覽器本機時區即為台灣時間，跨日時界須以台北日期判定。

### 成本閘門
- 本專案為純靜態、無 build、無相依套件、無 CDN／外部字體；新增付費服務、外部 API 或會產生費用的相依，須先經 Roy 明確同意，不得逕行加入。
- 遊戲分數僅為虛擬分數（fake play credit），保留「娛樂用／虛擬分數」聲明；不得加入真實金流或可兌換價值的機制。
- 未獲使用者明確要求時不代為 deploy（GitHub Pages／Cloudflare Workers 皆同，見上文「部署」）。

### 權限／刪除 fail-closed
- 每個動作先經 `why.*()` 判定且動作函式本身重查（鍵盤／console 路徑亦同）；`state.busy` 在任何 `await` 前同步設定。判定不通過就阻擋並以 `toast()` 說明原因，不得先執行再補救。
- 洗分、重設分數等破壞性操作須經 `confirmBox()` 確認；設定載入／匯入一律經 `validateSettings()` 夾值與修復，無效值不得直接套用。
- QA hook `window.__xiaomali` 完整功能僅限 localhost 或 `?debug=1`；不得在正式站台開放可改分數／設定的除錯入口。
- `CLOUDFLARE_API_TOKEN` 僅能由環境變數提供，禁止寫入 repo，或出現在 commit／PR／log／對話中。

### 測試／合併流程
- 合併前至少跑：`node --test tests/` 與 `node sim.js`（RTP 範圍、鎖燈規則、JP 凍結等斷言，任一失敗 exit 1）；改機率或判定邏輯時附上 sim 結果。
- 本 repo 目前沒有啟用的 GitHub Actions workflow：CI 範本在 `ci/github-actions-ci.yml`（尚未搬到 `.github/workflows/`），審查時不得宣稱「CI 已綠」；以本機上述指令的實際結果為準。Playwright e2e（`tests/e2e/`）不在 CI 內，涉及中獎慶祝動畫的變更另行手動跑並註明。
- UI 變更核對 iPhone 16 Pro Max 直式 430×932 與橫式版面：不裁切 safe-area、無頁面捲動、觸控目標 ≥ 44px；實機才能驗證的項目（觸覺回饋、靜音、發熱）須在 PR 註明未驗證，不得宣稱已通過。
